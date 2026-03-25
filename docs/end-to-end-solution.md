# GKE Gateway API + Apigee Service Extensions: End-to-End Solution

This document outlines a complete implementation of a multi-tenant API ingress layer using the GKE Gateway API and Apigee Service Extensions. This architecture replaces traditional ingress controllers like Kong, reducing operational overhead and leveraging native cloud capabilities.

## Introduction

Modern microservices architectures often rely on centralized gateways (e.g., Kong) to handle ingress traffic and apply policies. However, managing separate gateway pods and services can introduce operational complexity. We propose an alternative: **GKE Gateway API + Apigee Service Extensions**.

This solution uses the native GKE Gateway Controller to manage the load balancer infrastructure and delegates traffic processing (e.g., authentication, routing, transformations) to Apigee via a managed gRPC sidecar.

## Architecture Overview

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as GKE Gateway
    participant Extension as GCPTrafficExtension
    participant Apigee as Apigee Data Plane
    participant Backend as Tenant Service (digital/b2b)

    Client->>Gateway: Request (digital.example.com)
    Gateway->>Extension: Intercept Request
    Extension->>Apigee: gRPC Processing (digital-extension-backend)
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

The solution consists of three primary layers:

1.  **GKE Gateway API**: Defines the structural load balancer. It is managed by GKE and shared across namespaces.
2.  **Apigee Service Extensions**: Deployed via `GCPTrafficExtension`, these attach data plane processing rules to the Gateway.
3.  **Tenant Workloads**: Individual application namespaces (`digital`, `b2b`) that define their own routing logic via `HTTPRoute` resources.

### Component Breakdown

| Component | Responsibility | Location |
| :--- | :--- | :--- |
| **Gateway** (`internal-http`) | Shared L7 Load Balancer. | `gateway-system` |
| **ApigeeBackendService** (`apigee-extension-backend`) | Bridges the GKE Cluster to the Apigee data plane (via PSC). | `gateway-system` |
| **GCPTrafficExtension** (`apigee-extension`) | Attaches Apigee processing to the Gateway. Multiplexes traffic to different Apigee processors using metadata. | `gateway-system` |
| **HTTPRoute** (`digital-sample-route`) | Defines routing rules for the `digital` namespace. | `digital` |
| **HTTPRoute** (`b2b-sample-route`) | Defines routing rules for the `b2b` namespace. | `b2b` |

## Multi-Tenancy

The architecture promotes strong isolation while sharing infrastructure. Tenant teams (`digital`, `b2b`) implement their logic in their respective namespaces without impacting others. Only the `gateway-system` (maintained by network operator) is shared.

### Shared Infrastructure vs Tenant Workloads

```mermaid
graph TD
    subgraph Shared Infrastucture [gateway-system]
        Gateway[GKE Gateway]
        Extension[GCPTrafficExtension]
        Backend[ApigeeBackendService]
    end

    subgraph Tenant A [digital]
        RouteA[HTTPRoute digital-sample-route]
        ServiceA[Service digital-sample-svc]
        AppA[Deployment digital-sample-service]
    end

    subgraph Tenant B [b2b]
        RouteB[HTTPRoute b2b-sample-route]
        ServiceB[Service b2b-sample-svc]
        AppB[Deployment b2b-sample-service]
    end

    Gateway -.->|Allows traffic from| RouteA
    Gateway -.->|Allows traffic from| RouteB
    RouteA --> ServiceA
    RouteB --> ServiceB
    ServiceA --> AppA
    ServiceB --> AppB

    Gateway --> Extension
    Extension --> Backend
```

### Shared Infrastructure

The `gateway-system` namespace hosts the structural load balancer and the core Apigee bridge.

-   **`gateway.yaml`**: Defines a single `Gateway` that listens for traffic from all namespaces. Note the explicit filter to allow this:
    ```yaml
    listeners:
    - name: http
      allowedRoutes:
        namespaces:
          from: All
    ```
-   **`traffic-extension.yaml`**: Attaches a `GCPTrafficExtension` to the Gateway, defining which traffic should trigger Apigee processing. Match conditions filter traffic to specific tenant chains (e.g., by host).

### Tenant Configuration

Each tenant defines an `HTTPRoute` to bind their application service to the shared Gateway.

Example Tenant Config (`digital/digital.yaml`):
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: digital-sample-route
  namespace: digital
spec:
  parentRefs:
  - kind: Gateway
    name: internal-http
    namespace: gateway-system
  hostnames:
  - "digital.example.com"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: digital-sample-svc
      port: 80
```

## Traffic Management and Policy Execution

The processing logic is decoupled from the routing logic.

### 1. The Gateway Route
A request hits the GKE Load Balancer (`internal-http`). The browser resolves the IP address of the Gateway.

### 2. The Traffic Extension
GKE Gateway detects that the request matches a `GCPTrafficExtension` rule (e.g., `request.host == "digital.example.com"`).

### 3. The Apigee Bridge
The Gateway invokes the assigned `ApigeeBackendService` (via gRPC).

### 4. Multiplexing with Metadata
The GKE Gateway Controller uses specific metadata passed on the `ext_proc` gRPC stream to determine exactly which Apigee proxy to execute. You can override the default processor by updating the **`apigee-extension-processor`** metadata key inside your `GCPTrafficExtension` resources.

```yaml
  extensionChains:
  - name: digital-extension-chain
    matchCondition:
      celExpressions:
      - celMatcher: request.host == "digital.example.com"
    extensions:
    - name: digital-extension
      metadata:
        apigee-extension-processor : digital-extension-backend # Direct to this Apigee processor
      backendRef:
        group: apim.googleapis.com
        kind: ApigeeBackendService
        name: apigee-extension-backend
        port: 443
```

## Benefits
-   **Infrastructure Efficiency**: Re-use cloud routes and load balancer bindings without duplicating internal Google Cloud Backend Service definitions.
-   **Reduced Operational Overhead**: Delegate ingress management (scaling, patching) to GKE.
-   **Separation of Concerns**: Network operators own infrastructure, developers refine API logic.
-   **Native Capabilities**: Leverage standard GKE features for traffic splitting, header modification, and advanced routing.
