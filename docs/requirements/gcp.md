# SpecificAI Platform — GCP requirements

SpecificAI Platform is a self-hosted, Kubernetes-native application for
creating task-specific models. It runs entirely inside your own Google Cloud
project: your datasets, your trained models, and your inference traffic never
leave it.

This page lists the Google Cloud infrastructure to provision before installing
the platform Helm chart — the cluster, the node pools, the networking, and the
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

The platform is deployed onto a Google Kubernetes Engine cluster in your
project, new or existing. Both GKE modes are supported, and each has its own
values file.

| Cluster mode | Values file | Node provisioning |
|---|---|---|
| GKE Standard | `gcp-standard.values.yaml` | The chart renders a GKE `ComputeClass` per GPU tier and GKE auto-creates matching nodes on demand. Training and evaluation try flex-start nodes first, then on demand, on Google-managed (Autopilot mode) nodes. Requires GKE `1.34.1-gke.1829001` or later, a VPC-native cluster with Shielded GKE Nodes, at least one node pool without taints, and GKE Dataplane V2 if you use NetworkPolicies. Without these, set `global.computeClasses.autopilot: false` (GKE `1.33.3-gke.1136000` or later then suffices). |
| GKE Autopilot | `gcp-autopilot.values.yaml` | Google-managed nodes, selected through Autopilot's own compute classes and accelerator labels. Training and evaluation Jobs use a `ComputeClass` per GPU tier that tries flex-start nodes first, then on demand. Requires GKE `1.33.0-gke.1712000` or later. |

!!! warning "The chart cannot detect which mode your cluster runs in"

    Applying the wrong file leaves GPU pods pending indefinitely — Autopilot
    already manages its own compute classes, so the Standard file's
    `ComputeClass` objects do not do what you expect there, and the Autopilot
    file provisions nothing on a Standard cluster. Confirm the cluster mode
    before you choose.

On GKE Standard the chart also installs the NVIDIA device plugin DaemonSet,
because Standard nodes are not guaranteed to ship one preinstalled. Autopilot
installs the GPU driver and device plugin itself, so the chart's own DaemonSet
stays disabled there. Each values file already sets this correctly.

For the platform core, provision a dedicated node pool of `n2-standard-32`
with a minimum of two nodes. That is 64 vCPU and 256 GB against a floor of
26 vCPU and 50 GB, which leaves room for rolling upgrades and for the burst of
short-lived pods the platform creates while a job starts. A dedicated pool
also keeps the platform isolated from your other workloads. GPU capacity is
separate and is covered below.

The cluster needs Workload Identity Federation for GKE enabled — object
storage authentication depends on it, as described under **Cloud services**.

### Resource labels

Google requires a partner-solution tracking label on the Google Cloud
resources you provision for the platform. This is a Google Cloud resource
label — it is not a Kubernetes node label, and it is distinct from the
`workload` labels the chart uses for scheduling.

Set this exact label on the GKE cluster, on every node pool you create
(including GPU pools you pre-create yourself), on the reserved static IP, on
the GCS bucket, and on any other label-capable Google Cloud resource you
create for the platform.

| Label key | Label value |
|---|---|
| `goog-partner-solution` | `isol_plb32_001kf00001hbzkiia1_qmchpi3pls7rd4drgdwvxj7i47gj56fo` |

Keep the `goog-` prefix; Google requires it for partner-solution tracking.
Service accounts cannot carry resource labels, and neither can VPC networks,
subnets, or IAM bindings.

## Node pools

The chart schedules work onto six named tiers. Each tier is a `workload` label
value; the chart's node selectors and matching tolerations are already set in
the values files, so you do not assign these by hand. That Kubernetes
`workload` label is for scheduling only — it is not a substitute for the
Google Cloud resource label under **Resource labels**.

| Node pool | Instance type | Accelerator | Purpose |
|---|---|---|---|
| `gpu-high-performance` | `a2-highgpu-1g`, or `g4-standard-48` where A100 is unavailable | NVIDIA A100, or NVIDIA RTX PRO 6000 | Generative and high-VRAM training. |
| `gpu-basic` | `g2-standard-8` | NVIDIA L4 | Playground inference and general GPU training. |
| `gpu-low-performance` | `n1-standard-8` | NVIDIA T4 | Classification and NER training and evaluation. |
| `cpu-high-performance` | Platform core pool | — | Shares the platform core capacity. |
| `cpu-basic` | Platform core pool | — | CPU training, data processing, and evaluation. |
| `cpu-low-performance` | Platform core pool | — | Shares the platform core capacity. |

The three CPU tiers run on the platform core pool on GCP rather than on a
separate CPU pool; the platform distinguishes them so that other clouds can
separate them, and so you can split them later by overriding the tier's node
selector. On Autopilot the values file maps them to Autopilot's built-in
`Performance` and `Balanced` compute classes instead, because there is no
customer-named pool to share.

GPU accelerator availability varies by region and project quota. The
`ComputeClass` tiers the chart renders on GKE Standard default to
`nvidia-tesla-a100` on `a2-highgpu-1g` for `gpu-high-performance`,
`nvidia-l4` on `g2-standard-8` for `gpu-basic`, and `nvidia-tesla-t4` on
`n1-standard-8` for `gpu-low-performance`; set the accelerator for each tier
under `global.computeClasses.tiers` to match what your project can provision.
On Autopilot, the tiers are selected with the `cloud.google.com/gke-accelerator`
node label instead, as the values file shows.

A100 is offered in fewer regions than the other tiers' GPUs. Where your region
has no A100, or as a fallback when it runs out, use the NVIDIA RTX PRO 6000 for
`gpu-high-performance`: `nvidia-rtx-pro-6000` on `g4-standard-48`, one 96 GB
GPU. It needs GKE `1.34.0-gke.1662000` or later on Standard and
`1.34.1-gke.1829001` or later on Autopilot. On GKE Standard, add it to the
tier's `fallbacks`; GKE tries the A100 first and moves to the next entry when
it cannot get one:

```yaml
global:
  computeClasses:
    tiers:
      gpuHighPerformance:
        gpuType: nvidia-tesla-a100
        machineType: a2-highgpu-1g
        count: 1
        fallbacks:
          - gpuType: nvidia-rtx-pro-6000
            machineType: g4-standard-48
```

On Autopilot, where the tier is selected by accelerator label, point it at the
RTX PRO 6000 instead:

```yaml
global:
  gpuHighPerformanceNodeSelector:
    cloud.google.com/gke-accelerator: "nvidia-rtx-pro-6000"
```

If you prefer to pre-create GPU node pools yourself instead of letting GKE
auto-create them, set `global.computeClasses.create` to `false` and name the
pools `gpu-high-performance`, `gpu-basic`, and `gpu-low-performance` — the
chart then targets them by pool name automatically.

## Networking

From chart version 3.1.x the platform is exposed on GCP through the Kubernetes
Gateway API rather than a legacy Ingress. The chart renders the `Gateway` and
`HTTPRoute` objects; you provide the Gateway infrastructure.

1. Install the Gateway API CRDs (`gateway.networking.k8s.io/v1`) and verify
   with `kubectl get gatewayclass`.
2. Ensure a Gateway controller serves the cluster — the chart does not install
   one. On GKE, enable the built-in Gateway controller and use the
   `gke-l7-global-external-managed` GatewayClass.
3. Create a DNS record for `global.optuneAddress` pointing at the gateway's
   IP address. Reserving a named static IP keeps the record stable.

| Helm value | Meaning |
|---|---|
| `global.optuneAddress` | The hostname the platform is served on. Used as the Gateway host and as the base of the single sign-on redirect URI. |
| `global.gateway.enabled` | Use Gateway API. Set `true` on GCP, together with `global.ingress.createIngress: false` — the chart refuses to render both. |
| `global.gateway.gatewayClassName` | The GatewayClass the Gateway binds to. `gke-l7-global-external-managed` on GKE. |
| `global.gateway.namedAddress` | Name of a reserved static IP for the Gateway load balancer. Optional. |

TLS on GKE is handled by Certificate Manager: attach your certificate map
through the `networking.gke.io/certmap` annotation via
`global.gateway.annotations`.

Both GCP values files ship with the Gateway off (`global.gateway.enabled:
false`) and the chart's default `nginx` Ingress on, which GKE has no
controller for. Set these keys in your copy of the values file before you
install:

```yaml
global:
  ingress:
    createIngress: false
  gateway:
    enabled: true
    gatewayClassName: gke-l7-global-external-managed
    namedAddress: "<your reserved static IP name>" # optional
    annotations:
      networking.gke.io/certmap: "<your certificate map name>"
```

The cluster needs outbound connectivity to the GCS bucket, to the database, to
the registry the platform images are pulled from, and to the small set of
third-party endpoints listed under **Outbound endpoints** below.

## Cloud services

### Object storage

One dedicated GCS bucket holds datasets, checkpoints, and trained model
artifacts. Set it on `global.bucketName`.

The bucket must contain a `deployed_models/` prefix. The Triton inference
server uses it as its model repository path and will not start without it.

Enable CORS on the bucket. The platform uploads and downloads large files
directly from the browser using signed URLs, which fail without it.

```terraform
cors = [
  {
    origin          = ["https://<your platform hostname>"]
    method          = ["PUT"]
    response_header = ["ETag", "Content-Type"]
    max_age_seconds = 3600
  }
]
```

Add lifecycle rules so temporary download artifacts and staged dataset
uploads do not accumulate. The platform does not delete the objects under
these two prefixes itself.

```terraform
lifecycle_rules = [
  {
    action = { type = "Delete" }
    condition = {
      age            = 1
      matches_prefix = "downloads/"
    }
  },
  {
    action = { type = "Delete" }
    condition = {
      age            = 1
      matches_prefix = "temporary/"
    }
  }
]
```

Access is granted through Workload Identity Federation for GKE: create a
Google Cloud service account, grant it the **Storage Object Admin** role
(`roles/storage.objectAdmin`) on the bucket, and pass its email as
`global.roleId`. The chart annotates two Kubernetes service accounts with that
email: `specificai` (`global.serviceAccountName`), which the platform's own
pods run as, and `<release>-specificai-inference`, which runs each deployed
model's Triton server and reads the model from the bucket. To let them act as
the Google Cloud service account, grant the **Workload Identity User** role
(`roles/iam.workloadIdentityUser`) on the Google Cloud service account to
both; with the release name `specificai` from the install guide, they are
`serviceAccount:<your-project>.svc.id.goog[<namespace>/specificai]` and
`serviceAccount:<your-project>.svc.id.goog[<namespace>/specificai-specificai-inference]`.

The same service account signs the URLs the browser uploads and downloads
datasets through, using the IAM `signBlob` API. Grant it the **Service
Account Token Creator** role (`roles/iam.serviceAccountTokenCreator`) on
itself, not on the project, so it can sign only as itself. Without it,
dataset uploads fail with `Permission iam.serviceAccounts.signBlob denied`.

```bash
SA=<your service account email>
gcloud iam service-accounts add-iam-policy-binding "$SA" --project <your-project> \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:<your-project>.svc.id.goog[<namespace>/specificai]"
gcloud iam service-accounts add-iam-policy-binding "$SA" --project <your-project> \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:<your-project>.svc.id.goog[<namespace>/specificai-specificai-inference]"
gcloud iam service-accounts add-iam-policy-binding "$SA" --project <your-project> \
  --role roles/iam.serviceAccountTokenCreator \
  --member "serviceAccount:$SA"
```

**Vertex AI.** Enable the Vertex AI API (`aiplatform.googleapis.com`) in the
project. Grant that same service account the **Vertex AI User** role
(`roles/aiplatform.user`) so the platform can list models and run inference.
The role does not allow deploying or deleting models. If a predefined role is
not allowed, these permissions are enough: `aiplatform.models.list`,
`aiplatform.models.get`, `aiplatform.endpoints.predict`, and
`aiplatform.endpoints.get`.

**Instance pricing.** The platform calculates the cost of each training and
evaluation job from the on-demand price of the machine it ran on, which it
reads from the Cloud Billing Catalog API. Enable the Cloud Billing API
(`cloudbilling.googleapis.com`) in the project that owns the service account
in `global.roleId`:

```bash
gcloud services enable cloudbilling.googleapis.com \
  --project <your-service-account-project>
```

The service account needs no IAM role for this, and no access to your billing
account: the catalog holds public Google Cloud list prices only. While the API
is disabled, the pricing request fails with `HTTP Error 403: Forbidden`; jobs
still succeed but their cost is not recorded.

The Triton pods use the platform's Google Cloud service account by default.
To give them a dedicated, read-only inference service account on the same
bucket instead, pass the account's email as
`specificai-inference.serviceAccount.roleId`, and grant the Workload Identity
User role on that account, not the platform's, to
`<release>-specificai-inference`. That account needs both of these roles on
the bucket:

- `roles/storage.legacyBucketReader` — bucket get and list
  (`storage.buckets.get`).
- `roles/storage.objectViewer` — object get (`storage.objects.get`), required
  for Triton to read `config.pbtxt` and the model files.

The model-repository poll reads those objects after it has listed the bucket,
so a deploy fails when object get is missing.

The platform mounts the bucket with the Cloud Storage FUSE CSI driver, which
ships with GKE but is enabled per cluster. Autopilot enables it by default; on
GKE Standard, enable the add-on:

```bash
gcloud container clusters update <your-cluster> --region <your-region> \
  --project <your-project> --update-addons=GcsFuseCsiDriver=ENABLED
```

### Database

The platform stores its operational data in a MongoDB-compatible database.

| Service | Recommended tier |
|---|---|
| MongoDB Atlas | `M40` |

A smaller tier is workable for a proof of concept, with a migration planned
before production use. Supply the connection string as the
`DB_CONNECTION_STRING` key described under **Secrets**.

### Message broker

**No managed message broker is required.** The platform runs RabbitMQ inside
the cluster by default, installed and managed by the Helm chart, and the GCP
values files leave it that way.

If you would rather run a managed broker, the platform also speaks Kafka. Set
`common.env.data.MESSAGE_BROKER_TYPE` to `kafka`, point
`common.env.data.KAFKA_BOOTSTRAP_SERVERS` at your Kafka service, set
`KAFKA_SASL_MECHANISM` to what that service uses (`PLAIN` for most
Kafka-compatible services on GCP), and supply the `KAFKA_PASSWORD` key
described under **Secrets**. The default `KAFKA_ENV: cloud` is already correct
on GCP. Only one broker is active at a time.

--8<-- "_snippets/required-values-gcp.md"

--8<-- "_snippets/secrets.md"

--8<-- "_snippets/outbound-endpoints.md"

## Next steps

Once the cluster, the bucket, and the database exist, choose the values file
that matches your cluster mode — `gcp-standard.values.yaml` or
`gcp-autopilot.values.yaml` — fill in the placeholders it marks, and set the
Gateway keys shown under **Networking**.

Then follow the [install guide](../install.md) to pull the chart — it is public
on GitHub Container Registry and needs no credentials — install it with your
values file and your Docker token, and verify the deployment. If SpecificAI
has given your AWS account access to its ECR registry, follow the
[install guide (ECR)](../install-ecr.md) instead. The chart version you install
determines the platform version; see the changelog for what each release
contains.
