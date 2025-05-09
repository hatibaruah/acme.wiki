Welcome to the acme wiki!

Automating SSL Certificate Management on AKS with cert-manager, Let's Encrypt, FluxCD, and Helm
High-Level Overview
Install cert-manager on AKS
Deploy cert-manager via Helm to manage SSL certificates lifecycle inside your Kubernetes cluster.

Configure DNS-01 Challenge with Azure DNS
Use Azure DNS for automated domain validation by cert-manager via DNS-01 challenge.

Create ClusterIssuer for Let's Encrypt
Define a ClusterIssuer resource that tells cert-manager how to request certificates from Let's Encrypt using DNS validation.

Request Certificates via Certificate Resources
Define Certificate resources representing the desired SSL certificates for your domains.

Integrate Certificates with Ingress
Configure Kubernetes Ingress resources to use the generated certificates for TLS termination.

Automate Deployment with FluxCD
Use FluxCD GitOps to declaratively manage cert-manager, ClusterIssuer, Certificates, and Ingress manifests, enabling continuous automation.

Low-Level Step-by-Step Implementation
Step 1: Install cert-manager on AKS Using Helm
Add the Jetstack Helm repository and update:

bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
Create the cert-manager namespace:

bash
kubectl create namespace cert-manager
Install cert-manager with CRDs:

bash
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --version v1.17.1 \
  --set installCRDs=true
Verify cert-manager is running:

bash
kubectl get pods -n cert-manager
Step 2: Create Azure DNS Credentials Secret
Prepare your Azure Service Principal credentials (client ID, client secret, tenant ID, subscription ID).

Base64 encode each value:

bash
echo -n "<value>" | base64
Create a Kubernetes secret manifest azure-dns-secret.yaml:

text
apiVersion: v1
kind: Secret
metadata:
  name: azure-dns-secret
  namespace: cert-manager
data:
  client-secret: <base64-encoded-client-secret>
  tenant-id: <base64-encoded-tenant-id>
  subscription-id: <base64-encoded-subscription-id>
  client-id: <base64-encoded-client-id>
Apply the secret:

bash
kubectl apply -f azure-dns-secret.yaml
Step 3: Create ClusterIssuer for Let's Encrypt with Azure DNS
Create a clusterissuer.yaml file:

text
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-azure-dns
spec:
  acme:
    email: your_email@example.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory  # Use production URL for production
    privateKeySecretRef:
      name: letsencrypt-azure-account-key
    solvers:
    - dns01:
        azureDNS:
          clientID: <your-client-id>
          clientSecretSecretRef:
            name: azure-dns-secret
            key: client-secret
          tenantID: <your-tenant-id>
          subscriptionID: <your-subscription-id>
          resourceGroupName: <your-dns-resource-group>
          hostedZoneName: <your-dns-zone>
Apply the ClusterIssuer:

bash
kubectl apply -f clusterissuer.yaml
Step 4: Create Certificate Resource
Create a certificate.yaml file:

text
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: my-cert
  namespace: default
spec:
  secretName: my-cert-tls
  issuerRef:
    name: letsencrypt-azure-dns
    kind: ClusterIssuer
  commonName: your.domain.com
  dnsNames:
  - your.domain.com
Apply the certificate resource:

bash
kubectl apply -f certificate.yaml
cert-manager will automatically request the certificate and store it in the secret my-cert-tls.

Step 5: Configure Ingress to Use TLS Certificate
Create or update your ingress manifest, e.g., ingress.yaml:

text
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-azure-dns
spec:
  tls:
  - hosts:
    - your.domain.com
    secretName: my-cert-tls
  rules:
  - host: your.domain.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: your-service
            port:
              number: 80
Apply the ingress:

bash
kubectl apply -f ingress.yaml
Step 6: Automate with FluxCD
Bootstrap FluxCD on AKS (if not already installed):

bash
flux bootstrap github \
  --owner=your-github-username \
  --repository=your-gitops-repo \
  --branch=main \
  --path=clusters/aks
Add HelmRepository and HelmRelease manifests for cert-manager in your Git repo:

helmrepository.yaml:

text
apiVersion: source.toolkit.fluxcd.io/v1beta2
kind: HelmRepository
metadata:
  name: jetstack
  namespace: flux-system
spec:
  url: https://charts.jetstack.io
helmrelease-cert-manager.yaml:

text
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: cert-manager
  namespace: cert-manager
spec:
  chart:
    spec:
      chart: cert-manager
      version: 1.17.1
      sourceRef:
        kind: HelmRepository
        name: jetstack
        namespace: flux-system
  values:
    installCRDs: true
Add your ClusterIssuer, Certificate, and Ingress manifests to the Git repo under the FluxCD path.

Commit and push changes. FluxCD will automatically sync and deploy cert-manager and your certificate resources.