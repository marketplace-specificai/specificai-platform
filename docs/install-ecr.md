# SpecificAI Platform — Install guide (ECR)

This guide installs the platform with the Helm chart pulled from SpecificAI's
private Amazon ECR registry instead of public GitHub Container Registry. It is
the same chart, and every step other than where the chart comes from is the
same as in the [install guide (GHCR)](install.md).

## Before you start

You need:

- The infrastructure described on your cloud's requirements page —
  [AWS](requirements/aws.md), [Azure](requirements/azure.md),
  or [GCP](requirements/gcp.md).
- Pull access to the registry for your AWS account. Send your AWS account ID to
  SpecificAI; the registry refuses your pulls until the account is added.
- The AWS CLI v2, signed in to that account. The IAM identity you use needs
  `ecr:GetAuthorizationToken`, plus `ecr:BatchGetImage` and
  `ecr:GetDownloadUrlForLayer` on the repository; an administrator role
  already has them.
- Helm 3.8 or later and `kubectl` pointed at your cluster. On Helm 4, read
  the CRD note under [step 4 of the install guide (GHCR)](install.md#4-install)
  before installing.
- The **Docker username and read-only token** SpecificAI issued you. The
  platform's container images come from Docker Hub whichever registry the
  chart comes from — see the [access page](registry-access.md).

The chart is
`oci://390402537632.dkr.ecr.us-west-2.amazonaws.com/specificai/specificai-platform`.

## 1. Log in to the registry

```bash
aws ecr get-login-password --region us-west-2 | \
  helm registry login --username AWS --password-stdin \
  390402537632.dkr.ecr.us-west-2.amazonaws.com
```

The login lasts 12 hours. Run it again before any later pull, install or
upgrade.

## 2. Pull the chart

```bash
helm pull oci://390402537632.dkr.ecr.us-west-2.amazonaws.com/specificai/specificai-platform \
  --version 4.18.3
```

To inspect the chart before installing, render the downloaded file locally as
in [step 1 of the install guide (GHCR)](install.md#1-pull-the-chart); the
file name is the same.

## 3. Values file and Docker token

Follow [step 2](install.md#2-download-and-fill-in-your-values-file) and
[step 3](install.md#3-add-your-docker-token) of the install guide (GHCR). They
do not depend on where the chart comes from: you end up with your cluster's
values file in `VALUES_FILE` and your credentials in `secrets.values.yaml`.

## 4. Install

Any namespace works; the examples use `specificai`.

```bash
helm upgrade --install specificai \
  oci://390402537632.dkr.ecr.us-west-2.amazonaws.com/specificai/specificai-platform \
  --version 4.18.3 \
  --namespace specificai --create-namespace \
  --values "${VALUES_FILE}" \
  --values secrets.values.yaml \
  --timeout 30m
```

## 5. Verify

Follow [step 5 of the install guide (GHCR)](install.md#5-verify).

## 6. Upgrade

Review the
[changelog](https://github.com/marketplace-specificai/specificai-platform/blob/main/CHANGELOG.md)
and the [upgrade guide](upgrade.md) first. Then log in again (step 1) and run
the same command with the new version and the same two values files:

```bash
helm upgrade --install specificai \
  oci://390402537632.dkr.ecr.us-west-2.amazonaws.com/specificai/specificai-platform \
  --version <NEW_CHART_VERSION> \
  --namespace specificai \
  --values "${VALUES_FILE}" \
  --values secrets.values.yaml \
  --timeout 30m
```

If SpecificAI sent you a new Docker token with the new version, regenerate
`secrets.values.yaml` with it first, as in
[step 3 of the install guide (GHCR)](install.md#3-add-your-docker-token).

Chart signatures are published with the GHCR copy of each version; to verify
one, see the [install guide (GHCR)](install.md#optional-verify-the-chart-signature).

## Uninstall

```bash
helm uninstall specificai --namespace specificai
kubectl delete job/specificai-backend-migrator \
  configmap/specificai-env-migrator configmap/specificai-auth-config-migrator \
  secret/specificai-secrets-migrator secret/specificai-auth-secret-migrator \
  secret/docker-ro-creds-migrator \
  --namespace specificai --ignore-not-found
```

Helm does not delete the objects its hooks created. The second command removes
the database migration Job and its copies of your settings and credentials.

The data in your object storage and database is customer-owned infrastructure
and is not touched.
