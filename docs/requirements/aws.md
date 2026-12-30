# SpecificAI Platform — AWS requirements

SpecificAI Platform is a self-hosted, Kubernetes-native application for
creating task-specific models. It runs entirely inside your own AWS account:
your datasets, your trained models, and your inference traffic never leave it.

This page lists the AWS infrastructure to provision before installing the
platform Helm chart — the cluster, the node pools, the networking, and the
managed services the platform connects to. Provision what is described here,
then install the chart with the values file that matches your cluster.

Everything on this page is customer-owned. SpecificAI supplies the container
images, the Helm chart, and updates; you operate the infrastructure they run
on.

## Platform compute floor

The platform core must have this much capacity schedulable at all times.

| Resource | Floor |
|---|---|
| vCPU | 26 |
| Memory | 50 GB |

The floor covers the always-on platform services only. It excludes GPU
capacity and anything running outside the cluster. Training, evaluation, and
Playground inference run on GPU nodes that are provisioned on demand and
released when the work finishes, so GPU capacity is not part of the standing
footprint and is not billed while the platform is idle.

## Managed Kubernetes cluster

The platform is deployed onto an Amazon EKS cluster in your account, new or
existing. Both EKS modes are supported, and each has its own values file.

| Cluster mode | Values file | Node provisioning |
|---|---|---|
| EKS Auto Mode | `aws-auto-mode.values.yaml` | Auto Mode's built-in Karpenter-compatible controller and NodeClass. |
| EKS standard | `aws-standard.values.yaml` | Your own Karpenter controller; the chart renders an `EC2NodeClass` for it. |

!!! warning "The chart cannot detect which mode your cluster runs in"

    Applying the wrong file leaves GPU pods pending indefinitely, because the
    NodeClass or IAM role Karpenter needs to launch GPU nodes will not exist.
    Confirm the cluster mode before you choose.

On the standard path the chart also installs the NVIDIA device plugin
DaemonSet, because plain EC2 nodes do not come with one. Auto Mode installs the
GPU driver and device plugin itself, so the chart's own DaemonSet stays
disabled there. Each values file already sets this correctly.

For the platform core, provision a dedicated node group of `m7i.8xlarge` with
a minimum of two nodes. That is 64 vCPU and 256 GiB against a floor of 26 vCPU
and 50 GB, which leaves room for rolling upgrades and for the burst of
short-lived pods the platform creates while a job starts. A dedicated group
also keeps the platform isolated from your other workloads. GPU capacity is
separate and is covered below.

## Node pools

The chart schedules work onto six named tiers. Each tier is a `workload` label
value; the chart's node selectors and matching tolerations are already set in
the values files, so you do not assign these by hand.

| Node pool | Instance types | Accelerator | Purpose |
|---|---|---|---|
| `gpu-high-performance` | `g6e.4xlarge` | NVIDIA L40S | Generative and high-VRAM training. |
| `gpu-basic` | `g5` family | NVIDIA A10G | Playground inference and general GPU training. |
| `gpu-low-performance` | `g4dn` family | NVIDIA T4 | Classification and NER training and evaluation. |
| `cpu-high-performance` | `c6i`, `c6a` families | — | Shares the `cpu-basic` pool. |
| `cpu-basic` | `c6i`, `c6a` families | — | CPU training, data processing, and evaluation. |
| `cpu-low-performance` | `c6i`, `c6a` families | — | Shares the `cpu-basic` pool. |

The three CPU tiers deliberately map to one pool on AWS; the platform
distinguishes them so that other clouds can separate them, and so you can
split them later by overriding the tier's node selector.

Karpenter provisions these nodes on demand as jobs are queued and consolidates
them away five minutes after they go idle, so no GPU node runs continuously
just because the platform is online.

Each deployed model keeps one Triton pod (1 vCPU, 4.5 GiB) running on
`cpu-basic` for as long as it stays deployed, so a `cpu-basic` node stays up
while any model is deployed.

## Networking

The chart exposes the platform through a Kubernetes Ingress. You provide the
ingress controller; the chart does not install one.

| Helm value | Meaning |
|---|---|
| `global.optuneAddress` | The hostname the platform is served on. Used as the Ingress host and as the base of the single sign-on redirect URI. |
| `global.ingress.createIngress` | Whether the chart renders the Ingress. Default `true`. |
| `global.ingress.className` | The `ingressClassName` on the rendered Ingress. Default `nginx`. |
| `global.ingress.controller` | The controller behind that class: `nginx` (ingress-nginx, the default) or `traefik` (Traefik's Kubernetes Ingress provider). |

With `traefik`, set `global.ingress.className` to your Traefik IngressClass.
The chart then also renders Traefik `Middleware` objects for the public API
paths, so Traefik's Kubernetes CRD provider must be enabled (the Traefik Helm
chart enables it by default). Traefik reads each request for at most 60
seconds by default; raise `transport.respondingTimeouts.readTimeout` on its
entry points so large dataset uploads are not cut off.

The chart creates those Middlewares in the platform namespace by default. If
Traefik's CRD provider watches only some namespaces
(`providers.kubernetesCRD.namespaces`), it never loads them, Traefik does not
create the routes that reference them, and the public API paths stop working.
In that case set `global.ingress.traefik.middlewareNamespace` to a namespace the
provider watches. The chart then creates the Middlewares there, prefixes their
names with the platform namespace so that several platform installs can share
that namespace, and has the Ingresses reference them as
`<namespace>-<name>@kubernetescrd`. This does not need
`providers.kubernetesCRD.allowCrossNamespace`, which applies to IngressRoutes,
not to the Ingress annotations the chart uses. If you deploy with Argo CD, the
AppProject of the platform Application must allow that namespace as a
destination.

Two more Traefik options affect those references, whichever namespace holds
the Middlewares. If you set `providers.kubernetesIngress.crossProviderNamespaces`,
include the platform namespace in it. Leave `providers.kubernetesCRD.safeNaming`
unset or `false`: with it enabled, Traefik expects the form
`<namespace>_<name>@kubernetescrd` and does not create the platform's routes.

Create a DNS record for `global.optuneAddress` pointing at your ingress
controller's load balancer. Use a CNAME to the load balancer's DNS name rather
than an A record to a resolved address, which changes.

**TLS is terminated in front of the cluster on AWS.** The Ingress the chart
renders on AWS carries no `tls` block, so bring your own certificate — an ACM
certificate on the load balancer is the usual arrangement. The chart's
`global.ingress.createCertificateSecret` path is Azure-only and does nothing
here.

The cluster needs outbound connectivity to the S3 bucket, to the database,
to the registry the platform images are pulled from, and to the small set of
third-party endpoints listed under **Outbound endpoints** below. Gateway API
is not used on AWS; leave `global.gateway.enabled` at `false`.

## Cloud services

### Object storage

One dedicated S3 bucket holds datasets, checkpoints, and trained model
artifacts. Set it on `global.bucketName`, with the region on
`backend.storage.s3.region`.

The bucket must contain a `deployed_models/` prefix. The Triton inference
server uses it as its model repository path and will not start without it.

Enable CORS on the bucket. The platform uploads and downloads large files
directly from the browser using pre-signed URLs, which fail without it.

```terraform
cors_rule {
  allowed_headers = ["*"]
  allowed_methods = ["PUT"]
  allowed_origins = ["https://<your platform hostname>"]
  expose_headers  = ["ETag", "Content-Type"]
  max_age_seconds = 3000
}
```

Add a lifecycle rule so temporary download artifacts do not accumulate.

```terraform
rule {
  id     = "expire-downloads"
  status = "Enabled"
  filter { prefix = "downloads/" }
  expiration { days = 1 }
  noncurrent_version_expiration { noncurrent_days = 1 }
  abort_incomplete_multipart_upload { days_after_initiation = 1 }
}
```

Grant access with IAM Roles for Service Accounts and pass the role ARN as
`global.roleId`. Two Kubernetes service accounts in the platform namespace use
the role: `specificai` (`global.serviceAccountName`), which the platform's own
pods run as, and `<release>-specificai-inference`, which runs each deployed
model's Triton server and reads the model from the bucket. With the release
name `specificai` from the install guide, the role's trust policy must allow
both of these `sub` values:

- `system:serviceaccount:<namespace>:specificai`
- `system:serviceaccount:<namespace>:specificai-specificai-inference`

To give the Triton pods a separate role that can only read the bucket, pass
its ARN as `specificai-inference.serviceAccount.roleId` and trust the second
service account there instead. If you leave `global.roleId` empty, the
platform's own pods run with the EKS worker node role or an EKS Pod Identity
association instead, so attach the policy there. The Triton pods cannot use
EKS Pod Identity, because the AWS SDK inside Triton predates it: on that path,
give them an IRSA role through `specificai-inference.serviceAccount.roleId`.
These are the only S3 actions the platform performs, so the policy can stop
here.

```terraform
actions = [
  "s3:GetObject",
  "s3:PutObject",
  "s3:DeleteObject",
  "s3:AbortMultipartUpload",
  "s3:ListMultipartUploadParts"
]
resources = ["arn:aws:s3:::<your-bucket>/*"]

actions   = ["s3:ListBucket"]
resources = ["arn:aws:s3:::<your-bucket>"]
```

**Instance pricing.** The platform calculates the cost of each training and
evaluation job from the on-demand price of the instance it ran on, which it
reads from the AWS Price List API. Attach this statement to the same role the
platform's own pods run with. The Price List API does not support
resource-level permissions, so the resource must be `*`.

```terraform
actions   = ["pricing:GetProducts"]
resources = ["*"]
```

The permission gives read access to public AWS list prices only, not to your
bill or your usage. Without it, jobs still succeed but their cost is not
recorded.

### Database

The platform stores its operational data in a MongoDB-compatible database.
Either option below works; pick on your own operational preference.

| Service | Recommended tier |
|---|---|
| MongoDB Atlas | `M40` |
| Amazon DocumentDB | `db.r5.xlarge` |

A smaller tier is workable for a proof of concept, with a migration planned
before production use. Supply the connection string as the
`DB_CONNECTION_STRING` key described under **Secrets**.

### Message broker

**No managed message broker is required.** The platform runs RabbitMQ inside
the cluster by default, installed and managed by the Helm chart, and the AWS
values files leave it that way. You do not need to provision Amazon MSK.

If you would rather run a managed broker, the platform also speaks Kafka. Set
`common.env.data.MESSAGE_BROKER_TYPE` to `kafka`, point
`common.env.data.KAFKA_BOOTSTRAP_SERVERS` at your MSK cluster, and supply the
`KAFKA_PASSWORD` key described under **Secrets**. On MSK the defaults
`KAFKA_SASL_MECHANISM: SCRAM-SHA-512`, `KAFKA_SECURITY_PROTOCOL: SASL_SSL`, and
`KAFKA_ENV: cloud` are already correct. Only one broker is active at a time.

### Inference monitoring

**Optional.** The Inference & Monitoring tab of a deployed task shows its
latency, throughput, request volume, input and output sizes, predictions, and
recent request and response payloads. On AWS it needs the resources below in
your account. Without them, leave `global.inferenceMonitoring.enabled` at
`false`: the tab then shows no traffic and nothing else changes.

The data flows like this, and never leaves your account:

1. The inference gateway's OpenTelemetry Collector sidecar writes every
   inference request to a Kinesis data stream, up to 25 requests per gzipped
   record.
2. An enrichment Lambda function reads the stream, adds token counts, labels
   and confidence, and writes one row per request to each of two Firehose
   streams.
3. The Firehose streams write the rows to two Apache Iceberg tables in the
   Glue Data Catalog, stored in an S3 bucket: `prompts` (the full request and
   response payloads) and `stats` (metrics only).
4. The platform's backend queries the tables with Athena.

The chart creates none of these resources; it configures the gateway's
sidecar and the backend to use them. The data is kept until you delete it.

#### Names

Create every resource in the cluster's region, `global.cloudRegion`. The
chart derives three names from `global.runtimeEnv`, which is `local` when
empty, as the values files leave it. Use those names, or set yours:

| Resource | Name the chart expects | Value that overrides it |
|---|---|---|
| Kinesis data stream | `<runtimeEnv>_inference_events`, so `local_inference_events` | `global.inferenceMonitoring.streamName` |
| Glue database | `inference_<runtimeEnv>` with each `-` as `_`, so `inference_local` | `global.inferenceMonitoring.database` |
| Athena workgroup | `<runtimeEnv>-inference`, so `local-inference` | `global.inferenceMonitoring.athenaWorkgroup` |

The names of the other resources are yours to choose.

#### Resources

**Kinesis data stream.** Provisioned mode with one shard, 24-hour retention,
and server-side encryption with the AWS managed key `alias/aws/kinesis`. One
shard accepts 1 MiB or 1,000 records per second, and each record carries up
to 25 requests; add shards, or use on-demand mode, if your traffic needs
more. With a customer managed key instead, the gateway role below also needs
`kms:GenerateDataKey` on it and the enrichment function role `kms:Decrypt`.

**SQS queue for failed batches.** The on-failure destination of the
function's event source mapping, with 14-day retention and server-side
encryption. Lambda sends it the shard and sequence numbers of a batch it gave
up on, not the records, which stay on the stream for its retention period.

**S3 bucket for the tables.** Block all public access, encrypt with SSE-S3,
and set object ownership to bucket owner enforced. Do not add an expiration
rule: expiring objects under an Iceberg table corrupts it, and the Glue table
optimizers below remove old files safely. Leave versioning off as well, or the
files the optimizers delete stay behind as noncurrent versions. A transition
to Intelligent-Tiering is safe:

```terraform
rule {
  id     = "intelligent-tiering"
  status = "Enabled"
  filter {}
  transition {
    days          = 0
    storage_class = "INTELLIGENT_TIERING"
  }
  abort_incomplete_multipart_upload { days_after_initiation = 7 }
}
```

**Glue database and tables.** Create the database (its name cannot contain
`-`, which Iceberg's Glue catalog rejects), then create both tables with
Athena DDL, run in the Athena workgroup below. Firehose writes only to Iceberg
tables created through Iceberg's Glue catalog, as Athena does, so do not
create them in the Glue console or API. Replace the database and bucket
names, and keep every column name and type as shown: the enrichment function
writes these columns and the platform queries them.

```sql
CREATE TABLE IF NOT EXISTS inference_local.prompts (
  request_id string,
  workspace_id string,
  model_id string,
  task_id string,
  api_key_hint string,
  start_time timestamp,
  request_body string,
  response_body string,
  model_latency_ms double,
  input_tokens bigint,
  labels array<string>,
  status string,
  error_message string,
  confidence double,
  end_time timestamp,
  e2e_latency_ms double,
  model_version bigint
)
PARTITIONED BY (day(start_time))
LOCATION 's3://<lake-bucket>/prompts/'
TBLPROPERTIES ('table_type'='ICEBERG', 'format'='parquet', 'write_compression'='zstd')
```

```sql
CREATE TABLE IF NOT EXISTS inference_local.stats (
  request_id string,
  workspace_id string,
  model_id string,
  task_id string,
  api_key_hint string,
  start_time timestamp,
  model_latency_ms double,
  input_tokens bigint,
  labels array<string>,
  status string,
  confidence double,
  e2e_latency_ms double,
  model_version bigint,
  output_tokens bigint
)
PARTITIONED BY (day(start_time))
LOCATION 's3://<lake-bucket>/stats/'
TBLPROPERTIES ('table_type'='ICEBERG', 'format'='parquet', 'write_compression'='zstd')
```

**Glue table optimizers.** Every Firehose write commits a new Iceberg
snapshot and adds small files, so enable all three optimizers on both
tables, run as the optimizer role below:

| Optimizer | Recommended settings |
|---|---|
| Compaction | The default strategy |
| Snapshot retention | Expire snapshots older than 1 day, keep at least 1, and delete expired files |
| Orphan file deletion | Delete unreferenced files older than 3 days under the table's location |

**Enrichment Lambda function.** Python 3.12 runtime, x86_64 architecture,
handler `lambda_function.handler`, 512 MB of memory, and a 120-second
timeout, with the package SpecificAI provides (see **Enrichment function
package** below) and these environment variables:

| Variable | Value |
|---|---|
| `PROMPTS_DELIVERY_STREAM` | Name of the Firehose stream for `prompts` |
| `STATS_DELIVERY_STREAM` | Name of the Firehose stream for `stats` |
| `TIKTOKEN_CACHE_DIR` | `/var/task/tiktoken_cache` |

Create its log group, `/aws/lambda/<function-name>`, yourself, so the
function's role needs no `logs:CreateLogGroup`.

Give the function an event source mapping on the stream with these settings.
The function reports the first record it could not write and stops there, so
a retry starts at that record and the records after it are written once.

| Setting | Value |
|---|---|
| Starting position | `TRIM_HORIZON` |
| Batch size | 100 |
| Parallelization factor | 1 |
| Function response types | `ReportBatchItemFailures` |
| Split batch on error | Yes |
| Retry attempts | 3 |
| Maximum age of record | 3600 seconds |
| On-failure destination | The SQS queue above |

**Two Firehose streams**, one for each table, with Direct PUT as the source
and Apache Iceberg Tables as the destination:

- catalog: your account's Glue Data Catalog,
  `arn:aws:glue:<region>:<account-id>:catalog`;
- destination table: the Glue database and `prompts` (or `stats`), append
  only, with the S3 error output prefix `firehose-errors/prompts/` (or
  `firehose-errors/stats/`);
- buffer interval 0 seconds and buffer size 1 MiB, the minimums, so new
  requests reach the tab quickly;
- S3 backup of failed data only, to the table bucket with the same error
  prefix;
- CloudWatch error logging enabled. The Firehose role below can only put log
  events, so the log group and log stream must already exist: the console
  creates them for you, and with the API or Terraform create them yourself,
  for example the log group `/aws/kinesisfirehose/<stream-name>` with the log
  stream `DestinationDelivery`.

**Athena workgroup.** Athena engine version 3, because the platform's queries
are Trino SQL, with a query result location in a bucket of your choice,
results encrypted with SSE-S3, and the workgroup's settings overriding
client-side settings. A result bucket that expires objects after a few days
keeps it small. A per-query data usage limit stops a runaway query; 10 GiB is
ample. If the workgroup has no result location of its own, set
`global.inferenceMonitoring.athenaOutputLocation` to an
`s3://<bucket>/<prefix>/` location instead.

#### IAM

The policies below list every action each identity performs, in the same
form as the object storage policy above. They assume the Glue Data Catalog's default
IAM-only access; if Lake Formation governs your catalog, also grant these
roles access to the database and tables there.

**Gateway role.** A new IAM role for the inference gateway's Kubernetes
service account, `<release>-inference-gateway`. Its trust policy allows
`sts:AssumeRoleWithWebIdentity` through your cluster's OIDC provider, with
`aud` equal to `sts.amazonaws.com` and, with the release name `specificai`
from the install guide, this `sub` value:

- `system:serviceaccount:<namespace>:specificai-inference-gateway`

Pass its ARN as `global.inferenceMonitoring.gatewayRoleArn`; the chart adds it
to the service account as the `eks.amazonaws.com/role-arn` annotation. The
collector calls `kinesis:DescribeStream` when it starts and exits if the call
fails, so a missing stream or permission keeps the gateway pod from becoming
ready.

```terraform
actions = [
  "kinesis:DescribeStream",
  "kinesis:DescribeStreamSummary",
  "kinesis:ListShards",
  "kinesis:PutRecord",
  "kinesis:PutRecords"
]
resources = ["arn:aws:kinesis:<region>:<account-id>:stream/<stream-name>"]
```

**Enrichment function role.** Trusted by `lambda.amazonaws.com`.

```terraform
actions = [
  "kinesis:DescribeStream",
  "kinesis:DescribeStreamSummary",
  "kinesis:GetRecords",
  "kinesis:GetShardIterator",
  "kinesis:ListShards",
  "kinesis:SubscribeToShard"
]
resources = ["arn:aws:kinesis:<region>:<account-id>:stream/<stream-name>"]

actions   = ["firehose:PutRecordBatch"]
resources = [
  "arn:aws:firehose:<region>:<account-id>:deliverystream/<prompts-stream>",
  "arn:aws:firehose:<region>:<account-id>:deliverystream/<stats-stream>"
]

actions   = ["sqs:SendMessage"]
resources = ["arn:aws:sqs:<region>:<account-id>:<failure-queue>"]

actions   = ["logs:CreateLogStream", "logs:PutLogEvents"]
resources = ["arn:aws:logs:<region>:<account-id>:log-group:/aws/lambda/<function-name>:*"]
```

**Firehose role.** Trusted by `firehose.amazonaws.com`, on the condition that
`sts:ExternalId` equals your account ID. Both Firehose streams use it, for the
destination and for the S3 backup.

```terraform
actions   = ["glue:GetDatabase", "glue:GetTable", "glue:UpdateTable"]
resources = [
  "arn:aws:glue:<region>:<account-id>:catalog",
  "arn:aws:glue:<region>:<account-id>:database/<database>",
  "arn:aws:glue:<region>:<account-id>:table/<database>/*"
]

actions   = ["s3:AbortMultipartUpload", "s3:DeleteObject", "s3:GetObject", "s3:PutObject"]
resources = ["arn:aws:s3:::<lake-bucket>/*"]

actions   = ["s3:GetBucketLocation", "s3:ListBucket", "s3:ListBucketMultipartUploads"]
resources = ["arn:aws:s3:::<lake-bucket>"]

actions   = ["logs:PutLogEvents"]
resources = ["arn:aws:logs:<region>:<account-id>:log-group:<firehose-log-group>:*"]
```

**Table optimizer role.** Trusted by `glue.amazonaws.com`. The three
optimizers write their logs under `/aws-glue/iceberg-*`.

```terraform
actions   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"]
resources = ["arn:aws:s3:::<lake-bucket>/*"]

actions   = ["s3:ListBucket"]
resources = ["arn:aws:s3:::<lake-bucket>"]

actions   = ["glue:GetTable", "glue:UpdateTable"]
resources = [
  "arn:aws:glue:<region>:<account-id>:catalog",
  "arn:aws:glue:<region>:<account-id>:database/<database>",
  "arn:aws:glue:<region>:<account-id>:table/<database>/*"
]

actions   = ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"]
resources = [
  "arn:aws:logs:<region>:<account-id>:log-group:/aws-glue/iceberg-compaction/logs:*",
  "arn:aws:logs:<region>:<account-id>:log-group:/aws-glue/iceberg-retention/logs:*",
  "arn:aws:logs:<region>:<account-id>:log-group:/aws-glue/iceberg-orphan-file-deletion/logs:*"
]

# With the condition iam:PassedToService = glue.amazonaws.com
actions   = ["iam:PassRole"]
resources = ["<this role's ARN>"]
```

**Platform role.** The backend queries the tables as the platform's own
identity: the `global.roleId` role, or the node role or EKS Pod Identity
association when that is empty. Add:

```terraform
actions = [
  "athena:StartQueryExecution",
  "athena:GetQueryExecution",
  "athena:GetQueryResults",
  "athena:StopQueryExecution",
  "athena:GetWorkGroup"
]
resources = ["arn:aws:athena:<region>:<account-id>:workgroup/<workgroup>"]

actions   = ["glue:GetDatabase", "glue:GetTable", "glue:GetTables"]
resources = [
  "arn:aws:glue:<region>:<account-id>:catalog",
  "arn:aws:glue:<region>:<account-id>:database/<database>",
  "arn:aws:glue:<region>:<account-id>:table/<database>/*"
]

actions   = ["s3:GetObject"]
resources = ["arn:aws:s3:::<lake-bucket>/*"]

actions   = ["s3:GetBucketLocation", "s3:ListBucket"]
resources = ["arn:aws:s3:::<lake-bucket>", "arn:aws:s3:::<results-bucket>"]

actions   = ["s3:ListBucketMultipartUploads"]
resources = ["arn:aws:s3:::<results-bucket>"]

actions   = ["s3:AbortMultipartUpload", "s3:GetObject", "s3:ListMultipartUploadParts", "s3:PutObject"]
resources = ["arn:aws:s3:::<results-bucket>/*"]
```

#### Enrichment function package

The enrichment function's code is not published yet. Ask
[SpecificAI support](../support.md) for the package: a zip for the Python 3.12
x86_64 runtime with its dependencies and tokenizer data included, ready to
upload as the function's code.

#### Values

The AWS values files already carry the `global.inferenceMonitoring` block,
with `enabled: false`, the other keys commented out and every key described,
and they set `inference-gateway.enabled: true`. Once the resources and roles
above exist, set `enabled` to `true` and uncomment `gatewayRoleArn` with the
gateway role's ARN, keeping `global.cloudRegion` set as the values files
require:

```yaml
global:
  inferenceMonitoring:
    enabled: true
    gatewayRoleArn: "arn:aws:iam::<account-id>:role/<gateway-role>"
    # Only when your names differ from the ones above:
    # streamName: ""
    # database: ""
    # athenaWorkgroup: ""
    # Only for a workgroup without its own result location:
    # athenaOutputLocation: "s3://<bucket>/<prefix>/"

inference-gateway:
  enabled: true
```

The chart refuses to render with `enabled: true` when `inference-gateway.enabled`
is not `true`, when `global.cloudRegion` is empty, or on a cloud other than
AWS. Requests made before the upgrade are not recorded.

#### Verify

After the upgrade, each gateway pod runs three ready containers, `envoy`,
`inference-gateway` and `otel-collector`:

```bash
kubectl get pods -n <namespace> -l app.kubernetes.io/name=inference-gateway
```

Send a request to one of your deployed models. Its row usually reaches the
tables within a minute; check with this query in the Athena workgroup, using
your database name:

```sql
SELECT start_time, model_id, status, model_latency_ms, input_tokens, output_tokens
FROM inference_local.stats
ORDER BY start_time DESC
LIMIT 10
```

The request then shows on its task's Inference & Monitoring tab, which
refreshes every minute, with its payloads under Recent Payloads.

If no row appears, look at the `otel-collector` container's logs, the
enrichment function's log group and `Errors` metric, the SQS queue for failed
batches, objects under `firehose-errors/` in the table bucket, and the
Firehose streams' log groups. If the rows are there but the tab shows no
traffic, the platform's backend logs the warning "Inference monitoring query
failed" with Athena's error, usually a permission the platform role lacks.

#### Turning it off

Set `global.inferenceMonitoring.enabled` back to `false` and upgrade. The
gateway runs without its sidecar, the tab shows no traffic, and requests made
while it is off are never recorded. The tables keep the data they hold.

Turn it off before you delete the Kinesis stream or the gateway role: a
gateway that cannot describe its stream does not become ready the next time
it starts. A provisioned shard is billed by the hour whether or not requests
flow, so delete the stream once you no longer need it. To remove the recorded
data, empty and delete the table bucket.

--8<-- "_snippets/required-values-aws.md"

--8<-- "_snippets/secrets.md"

--8<-- "_snippets/outbound-endpoints.md"

## Next steps

Once the cluster, the bucket, and the database exist, choose the values file
that matches your cluster mode — `aws-auto-mode.values.yaml` or
`aws-standard.values.yaml` — and fill in the placeholders it marks.

Then follow the [install guide](../install.md) to pull the chart — it is public
on GitHub Container Registry and needs no credentials — install it with your
values file and your Docker token, and verify the deployment. If SpecificAI
has given your AWS account access to its ECR registry, follow the
[install guide (ECR)](../install-ecr.md) instead. The chart version you install
determines the platform version; see the changelog for what each release
contains.
