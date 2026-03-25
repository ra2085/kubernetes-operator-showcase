# Decoupling Apigee Backend Services from GKE Traffic Extensions

## Introduction
The Apigee GKE Gateway Controller allows standard Service Extensions to route natively. This architecture involves two primary Custom Resource Definitions (CRDs) which work together can be decoupled for advanced use cases:

1. **`ApigeeBackendService`**: Provisions the required Private Service Connect (PSC) Network Endpoint Groups (NEGs), creates the corresponding Cloud Load Balancer Backend services, and provides a default target-less proxy to hold endpoints open.
2. **`GCPTrafficExtension`**: Attaches data plane processing instructions to specific GKE Gateway routes and triggers the gRPC External Processing callout using the physical infrastructure created by `ApigeeBackendService`.

## Decoupled Architecture

By decoupling these two concepts, advanced users can re-use a single `ApigeeBackendService` (which defines the structural VPC routes into Apigee) across multiple `GCPTrafficExtension` invocations. This speeds up deployment iteration and promotes architectural consistency.

### 1. The Network Bridge
Deploy a single `ApigeeBackendService` per Apigee environment. This will automatically provision and maintain accurate PSC NEGs regardless of environment scaling.

### 2. Multiplexing with Metadata
The GKE Gateway Controller uses specific metadata passed on the `ext_proc` gRPC stream to determine exactly which Apigee proxy to execute. You can override the default processor by updating the **`apigee-extension-processor`** metadata key inside your `GCPTrafficExtension` resources.

```yaml
apiVersion: networking.gke.io/v1
kind: GCPTrafficExtension
metadata:
  name: dynamic-routing-extension
spec:
  targetRefs:
  - group: "gateway.networking.k8s.io"
    kind: Gateway
    name: main-gateway
  extensionChains:
  - name: my-routing-chain
    matchCondition:
      celExpressions:
      - celMatcher: request.path.startsWith("/")
    extensions:
    - name: dynamic-apigee-routing
      authority: api.your-company.com
      
      # 1. Direct the cloud route to your existing reusable ApigeeBackendService
      backendRef:
        group: apim.googleapis.com
        kind: ApigeeBackendService
        name: common-apigee-backend-bridge
        port: 443
        
      # 2. Instruct Apigee exactly which proxy to call
      metadata:
        apigee-extension-processor: target-custom-proxy-deployed-in-ui
      
      supportedEvents:
      - RequestHeaders
      - RequestBody
      - ResponseHeaders
      - ResponseBody
      timeout: 1s
```

## Benefits
- **Infrastructure efficiency**: Re-use cloud routes and load balancer bindings without duplicating internal Google Cloud Backend Service definitions.
- **Separation of Concerns**: Network operators own and bridge structural VPC connections via the `ApigeeBackendService`, while developers refine and iterate on API Proxy logic using the `GCPTrafficExtension`.
