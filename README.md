# GKE Gateway API + Apigee Service Extensions Showcase

This repository demonstrates a complete, multi-tenant API ingress solution using the **GKE Gateway API** and **Apigee Service Extensions**. It provides a scalable, enterprise-grade architecture that replaces traditional ingress controllers (like Kong) with native cloud load balancing and advanced policy execution.

## Key Features

- **Native Cloud Load Balancing**: Uses the GKE Gateway API for structural routing.
- **Advanced Policy Execution**: Delegates request/response processing to Apigee via managed gRPC (Service Extensions).
- **Multi-Tenancy**: Highlights isolation and routing for distinct namespaces (`digital`, `b2b`) while sharing a single structural infrastructure (Gateway, Traffic Extension, BackendService).
- **Dynamic Routing**: Multiplexes traffic to different Apigee processors based on metadata.

## Architecture

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as GKE Gateway
    participant Extension as GCPTrafficExtension
    participant Apigee as Apigee Data Plane
    participant Backend as Tenant Service (digital/b2b)

    Client->>Gateway: Request
    Gateway->>Extension: Intercept Request
    Extension->>Apigee: gRPC Processing
    Apigee-->>Extension: Result/Modifications
    Extension-->>Gateway: Proceed
    Gateway->>Backend: Forward to Tenant Service
    Backend-->>Gateway: Response
    Gateway->>Extension: Intercept Response
    Extension->>Apigee: gRPC Processing
    Apigee-->>Extension: Result/Modifications
    Extension-->>Gateway: Proceed
    Gateway-->>Client: Response
```

## Project Structure

```text
├── b2b/               # B2B tenant namespace configurations
│   └── b2b.yaml       # Deployment, Service, HTTPRoute
├── digital/           # Digital tenant namespace configurations
│   └── digital.yaml   # Deployment, Service, HTTPRoute
├── gateway-system/    # Shared GKE Gateway infrastructure
│   ├── apigee-service.yaml # Apigee gRPC Bridge
│   ├── gateway.yaml   # Shared structural Load Balancer
│   └── traffic-extension.yaml # Apigee Service Extension bindings
└── docs/              # Detailed documentation
    ├── end-to-end-solution.md # Comprehensive guide
    └── apigee-operator-service-extensions.md # Decoupling pattern
```

## Installation

> [!IMPORTANT]
> This guide assumes that you have already provisioned an Apigee X or Apigee hybrid environment.

The Apigee Operator for Kubernetes manages the lifecycle of Apigee resources within your GKE cluster. Follow these steps to install it.

### 1. Set Environment Variables

```bash
export PROJECT_ID=your-project-id
export CLUSTER_NAME=your-cluster-name
export REGION=your-cluster-region
export APIGEE_ORG=$PROJECT_ID
```

### 2. Enable Required APIs

```bash
gcloud services enable \
    apigee.googleapis.com \
    compute.googleapis.com \
    networkservices.googleapis.com \
    container.googleapis.com \
    --project=$PROJECT_ID
```

### 3. Configure Credentials

```bash
# Get cluster credentials
gcloud container clusters get-credentials $CLUSTER_NAME \
    --location=$REGION \
    --project=$PROJECT_ID

# Create Google Service Account
gcloud iam service-accounts create apigee-apim-gsa

# Grant required roles
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:apigee-apim-gsa@$PROJECT_ID.iam.gserviceaccount.com" \
    --role "roles/apigee.admin"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:apigee-apim-gsa@$PROJECT_ID.iam.gserviceaccount.com" \
    --role "roles/networkservices.serviceExtensionsAdmin"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:apigee-apim-gsa@$PROJECT_ID.iam.gserviceaccount.com" \
    --role "roles/compute.networkAdmin"

gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member "serviceAccount:apigee-apim-gsa@$PROJECT_ID.iam.gserviceaccount.com" \
    --role "roles/compute.loadBalancerAdmin"
```

### 4. Create Workload Identity

```bash
gcloud iam service-accounts add-iam-policy-binding apigee-apim-gsa@$PROJECT_ID.iam.gserviceaccount.com \
    --role roles/iam.workloadIdentityUser \
    --member "serviceAccount:$PROJECT_ID.svc.id.goog[apim/apim-ksa]"
```

### 5. Install Operator via Helm

```bash
# Create namespace
kubectl create ns apim

# Install CRDs
helm install apigee-apim-crds -n apim \
  oci://us-docker.pkg.dev/apigee-release/apigee-k8s-tooling-helm-charts/apigee-apim-operator-crds \
  --version 1.1.1 \
  --atomic

# Install Operator
helm install apigee-apim-operator -n apim \
  oci://us-docker.pkg.dev/apigee-release/apigee-k8s-tooling-helm-charts/apigee-apim-operator-helm \
  --version 1.1.1 \
  --set projectId=$PROJECT_ID \
  --set serviceAccount=apigee-apim-gsa@$PROJECT_ID.iam.gserviceaccount.com \
  --set apigeeOrg=$PROJECT_ID \
  --set generateEnv=FALSE \
  --atomic
```

### 6. Verify Installation

```bash
kubectl get pods -n apim
```
Expect to see `apigee-apim-operator-*` in a `Running` state.

## Getting Started

### Prerequisites

- A GKE cluster with Gateway API enabled.
- Apigee X or hybrid environment with Service Extensions capability.

### Deployment Order

1.  **Shared Infrastructure**:
    ```bash
    kubectl apply -f gateway-system/gateway.yaml
    kubectl apply -f gateway-system/apigee-service.yaml
    kubectl apply -f gateway-system/traffic-extension.yaml
    ```
2.  **Tenant Applications**:
    ```bash
    kubectl apply -f digital/digital.yaml
    kubectl apply -f b2b/b2b.yaml
    ```

## Documentation

For a detailed breakdown of the architecture, multi-tenancy model, and traffic management, see the [End-to-End Solution](docs/end-to-end-solution.md).

For `curl` commands to verify the routing and traffic extension logic, see the [Curl Test Cases](docs/test-cases.md).
