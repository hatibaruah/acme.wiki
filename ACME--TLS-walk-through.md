Automating TLS Certificate Provisioning in AKS using Cert-Manager, Let's Encrypt, and GitHub Enterprise

Overview

This document provides a consolidated guide to automate the provisioning and renewal of TLS certificates for cloud.health.org using cert-manager, Let's Encrypt, and Flux CD in an Azure Kubernetes Service (AKS) environment. The setup uses GitHub Enterprise (ase.cloud.github.com) as the GitOps repository and Cloudflare as the DNS provider.

Prerequisites

Azure CLI, kubectl, Helm, Flux CLI installed

Access to an AKS cluster

A GitHub Enterprise repository (e.g., ase.cloud.github.com/org/aks-gitops-infra)

Cloudflare API Token with DNS zone edit permissions (stored securely in Azure Key Vault)

Domain: cloud.health.org managed in Cloudflare

High-Level Architecture

GitOps Repository: GitHub Enterprise

Continuous Delivery: Flux CD

TLS Management: cert-manager

Certificate Authority: Let's Encrypt (ACME)

DNS Challenge: Cloudflare DNS01

Deployment Tool: Helm

Namespace: All resources in a custom namespace (tls-infra)

Step-by-Step Implementation

Step 1: Set Up GitHub Enterprise Repo

Create a private repository on ase.cloud.github.com (e.g., aks-gitops-infra).

Create directory structure:

aks-gitops-infra/
├── clusters/
│   └── aks-dev/
│       ├── flux-system/
│       └── infrastructure/
│           ├── cert-manager/
│           └── namespaces/
└── charts/
    └── cert-manager-config/

Step 2: Bootstrap Flux CD

flux bootstrap github \
  --hostname=ase.cloud.github.com \
  --owner=my-org \
  --repository=aks-gitops-infra \
  --branch=main \
  --path=clusters/aks-dev \
  --personal=false

Step 3: Deploy cert-manager via Flux

3.1 Create HelmRepository

File: clusters/aks-dev/infrastructure/cert-manager/helmrepo.yaml

apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: jetstack
  namespace: flux-system
spec:
  url: https://charts.jetstack.io
  interval: 10m

3.2 Create HelmRelease

File: clusters/aks-dev/infrastructure/cert-manager/helmrelease.yaml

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

Step 4: Prepare Custom Helm Chart (cert-manager-config)

Directory Structure:

charts/cert-manager-config/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── namespace.yaml
    ├── azure-keyvault-secret.yaml
    ├── clusterissuer.yaml
    └── certificate.yaml

Chart.yaml

apiVersion: v2
name: cert-manager-config
description: TLS automation using Cloudflare and Let's Encrypt
type: application
version: 0.1.0

values.yaml

namespace: tls-infra
cloudflare:
  email: your-email@example.com
acme:
  email: your-email@example.com
  server: https://acme-v02.api.letsencrypt.org/directory
  privateKeySecretName: letsencrypt-private-key
certificate:
  domain: cloud.health.org
  secretName: cloud-health-org-tls
azureKeyVault:
  name: my-keyvault
  secretName: cloudflare-api-token

namespace.yaml

apiVersion: v1
kind: Namespace
metadata:
  name: {{ .Values.namespace }}

azure-keyvault-secret.yaml

apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: cloudflare-api-token-secret
  namespace: {{ .Values.namespace }}
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: azure-keyvault
    kind: ClusterSecretStore
  target:
    name: cloudflare-api-token-secret
    creationPolicy: Owner
  data:
    - secretKey: api-token
      remoteRef:
        key: {{ .Values.azureKeyVault.secretName }}

clusterissuer.yaml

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

certificate.yaml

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

Step 5: Flux HelmRelease for cert-manager-config

File: clusters/aks-dev/infrastructure/cert-manager-config/helmrelease.yaml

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
    acme:
      email: your-email@example.com
      server: https://acme-v02.api.letsencrypt.org/directory
      privateKeySecretName: letsencrypt-private-key
    certificate:
      domain: cloud.health.org
      secretName: cloud-health-org-tls
    azureKeyVault:
      name: my-keyvault
      secretName: cloudflare-api-token

Step 6: Configure Azure Key Vault Integration

Ensure the Azure Key Vault my-keyvault contains a secret cloudflare-api-token with your Cloudflare token.

Configure ClusterSecretStore for External Secrets:

apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: azure-keyvault
spec:
  provider:
    azurekv:
      tenantId: <TENANT_ID>
      vaultUrl: https://my-keyvault.vault.azure.net/
      authSecretRef:
        clientId:
          name: azure-auth
          key: client-id
          namespace: external-secrets
        clientSecret:
          name: azure-auth
          key: client-secret
          namespace: external-secrets
        tenantId:
          name: azure-auth
          key: tenant-id
          namespace: external-secrets

Step 7: Commit and Push

git add .
git commit -m "Add cert-manager TLS automation with Azure Key Vault"
git push origin main

Flux will automatically detect and apply the changes.

Step 8: Validate

kubectl get pods -n tls-infra
kubectl get certificate -n tls-infra
kubectl describe certificate cloud-health-org-cert -n tls-infra
kubectl get secret cloud-health-org-tls -n tls-infra

Notes

All cert-manager resources run in tls-infra namespace.

Cloudflare token is securely referenced via Azure Key Vault using External Secrets.

Use SealedSecrets or Key Vault for other sensitive data.
