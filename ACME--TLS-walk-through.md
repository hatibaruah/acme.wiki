# Automating TLS Certificate Provisioning in AKS using Cert-Manager, Let's Encrypt, and GitHub Enterprise

## Overview

This document provides a consolidated guide to automate the provisioning and renewal of TLS certificates for `cloud.native.com` using cert-manager, Let's Encrypt, and Flux CD in an Azure Kubernetes Service (AKS) environment. The setup uses GitHub Enterprise (`native1233.cloud.github.com`) as the GitOps repository and Cloudflare as the DNS provider.

## Prerequisites

* Azure CLI, kubectl, Helm, Flux CLI installed
* Access to an AKS cluster
* A GitHub Enterprise repository (e.g., `ase.cloud.github.com/org/aks-gitops-infra`)
* Cloudflare API Token with DNS zone edit permissions
* Domain: `cloud.health.org` managed in Cloudflare

## High-Level Architecture

* **GitOps Repository**: GitHub Enterprise
* **Continuous Delivery**: Flux CD
* **TLS Management**: cert-manager
* **Certificate Authority**: Let's Encrypt (ACME)
* **DNS Challenge**: Cloudflare DNS01
* **Deployment Tool**: Helm
* **Namespace**: All resources in a custom namespace (`tls-infra`)

---

## Step-by-Step Implementation

### Step 1: Set Up GitHub Enterprise Repo

1. Create a private repository on `native1233.cloud.github.com` (e.g., `aks-gitops-infra`).
2. Create directory structure:

   ```
   aks-gitops-infra/
   ├── clusters/
   │   └── aks-dev/
   │       ├── flux-system/
   │       └── infrastructure/
   │           ├── cert-manager/
   │           └── namespaces/
   └── charts/
       └── cert-manager-config/
   ```

### Step 2: Bootstrap Flux CD

```bash
flux bootstrap github \
  --hostname=native1233.cloud.github.com \
  --owner=my-org \
  --repository=aks-gitops-infra \
  --branch=main \
  --path=clusters/aks-dev \
  --personal=false
```

### Step 3: Deploy cert-manager via Flux

#### 3.1 Create HelmRepository

File: `clusters/aks-dev/infrastructure/cert-manager/helmrepo.yaml`

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: jetstack
  namespace: flux-system
spec:
  url: https://charts.jetstack.io
  interval: 10m
```

#### 3.2 Create HelmRelease

File: `clusters/aks-dev/infrastructure/cert-manager/helmrelease.yaml`

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: cert-manager
  namespace: flux-system
spec:
  releaseName: cert-manager
  chart:
    spec:
      chart: cert-manager
      version: v1.14.3
      sourceRef:
        kind: HelmRepository
        name: jetstack
        namespace: flux-system
  install:
    crds: Create
  values:
    installCRDs: true
```

### Step 4: Prepare Custom Helm Chart (`cert-manager-config`)

#### Directory Structure:

```
charts/cert-manager-config/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── namespace.yaml
    ├── cloudflare-secret.yaml
    ├── clusterissuer.yaml
    └── certificate.yaml
```

#### Chart.yaml

```yaml
apiVersion: v2
name: cert-manager-config
description: TLS automation using Cloudflare and Let's Encrypt
type: application
version: 0.1.0
```

#### values.yaml

```yaml
namespace: tls-infra
cloudflare:
  email: your-email@example.com
  apiToken: ""
acme:
  email: your-email@example.com
  server: https://acme-v02.api.letsencrypt.org/directory
  privateKeySecretName: letsencrypt-private-key
certificate:
  domain: native.health.com
  secretName: cloud-health-org-tls
```

#### namespace.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: {{ .Values.namespace }}
```

#### cloudflare-secret.yaml

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: cloudflare-api-token-secret
  namespace: {{ .Values.namespace }}
type: Opaque
stringData:
  api-token: {{ .Values.cloudflare.apiToken | quote }}
```

#### clusterissuer.yaml

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-cloudflare
spec:
  acme:
    email: {{ .Values.acme.email }}
    server: {{ .Values.acme.server }}
    privateKeySecretRef:
      name: {{ .Values.acme.privateKeySecretName }}
    solvers:
    - dns01:
        cloudflare:
          email: {{ .Values.cloudflare.email }}
          apiTokenSecretRef:
            name: cloudflare-api-token-secret
            key: api-token
```

#### certificate.yaml

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: cloud-health-org-cert
  namespace: {{ .Values.namespace }}
spec:
  secretName: {{ .Values.certificate.secretName }}
  issuerRef:
    name: letsencrypt-cloudflare
    kind: ClusterIssuer
  dnsNames:
  - {{ .Values.certificate.domain }}
```

### Step 5: Flux HelmRelease for cert-manager-config

File: `clusters/aks-dev/infrastructure/cert-manager-config/helmrelease.yaml`

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: cert-manager-config
  namespace: flux-system
spec:
  chart:
    spec:
      chart: ./charts/cert-manager-config
      sourceRef:
        kind: GitRepository
        name: aks-gitops-infra
        namespace: flux-system
  interval: 5m
  values:
    namespace: tls-infra
    cloudflare:
      email: your-email@example.com
      apiToken: ${CLOUDFLARE_TOKEN}
    acme:
      email: your-email@example.com
      server: https://acme-v02.api.letsencrypt.org/directory
      privateKeySecretName: letsencrypt-private-key
    certificate:
      domain: native1233.health.org
      secretName: cloud-health-org-tls
```

> Replace `${CLOUDFLARE_TOKEN}` with secure method (SealedSecrets or External Secrets).

### Step 6: Commit and Push

```bash
git add .
git commit -m "Add cert-manager TLS automation"
git push origin main
```

Flux will automatically detect and apply the changes.

### Step 7: Validate

```bash
kubectl get pods -n tls-infra
kubectl get certificate -n tls-infra
kubectl describe certificate cloud-health-org-cert -n tls-infra
kubectl get secret native.cloud-tls -n tls-infra
```

---

## Notes

* All cert-manager resources run in `tls-infra` namespace.
* Certificates can be exported using Kubernetes External Secrets or manual sync if workload is outside AKS.
* Secure secrets handling is highly recommended using tools like SealedSecrets, External Secrets Operator, or Azure Key Vault.

---

## Outcome

After following this guide, AKS will automatically issue and renew TLS certificates for `cloud.health.org` using Let's Encrypt via DNS validation with Cloudflare, managed through Flux CD and Helm charts in a GitHub Enterprise repo.
