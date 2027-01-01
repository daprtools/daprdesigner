# Dapr Designer — EMF Metamodel (`daprdesigner`)
This repository contains the **Eclipse Modeling Framework (EMF)** metamodel, edit providers, and generated editor plugins for **Dapr Designer**, an open-source visual modeler and YAML configuration generator for [Dapr (Distributed Application Runtime)](https://dapr.io).
- **Website & Documentation:** https://daprtools.github.io/
- **Sirius Designer & Acceleo Generators:** https://github.com/daprtools/odesign
- **Downloadable Eclipse Plugin:** [`DaprDesignerUpdateSite.zip`](https://github.com/daprtools/odesign/raw/development/DaprDesignerUpdateSite.zip)
---
## Repository Structure
| Bundle / Folder | Description |
| --- | --- |
| `daprdesigner/` | Core EMF metamodel (`model/daprdesigner.emf`, `daprdesigner.ecore`, `daprdesigner.genmodel`, `daprdesigner.aird`) and generated Java model classes (`src-gen/`). |
| `daprdesigner.edit/` | EMF.Edit item providers, label/property descriptors, and node icons (`icons/full/`). |
| `daprdesigner.editor/` | Generated EMF multi-page tree editor plugin. |
---
## Metamodel Overview
- **Namespace URI:** `http://dapr.io/daprtools/daprdesigner`
- **Prefix:** `daprdesigner`
- **Source Format:** Emfatic (`daprdesigner/model/daprdesigner.emf`) compiled to Ecore (`daprdesigner.ecore`)
### Core Hierarchy
- **`DaprArchitecture`**: Root container holding top-level `Block` elements.
- **`Block`** (`BlockType`): Hierarchical groupings for `ENVIRONMENT`, `MICROSERVICES`, `ACTORS`, `JOBS`, `WORKFLOW`, `PUBSUB`, `STATESTORE`, `SECRETSTORE`, `BINDINGS`, `CONFIGURATION`, `CONFIGURATIONGROUP`, `CONVERSATION`, `CRYPTOGRAPHY`, `DISTRIBUTEDLOCK`, and `MIDDLEWARE`.
- **`NodeBlocks`** (`NodeBlockType`): Typed diagram containers organizing individual Dapr resources.
- **`Namespace` & `Trustdomain`**: Isolation and identity boundaries referenced by apps, components, and access-control policies.
### Modeled Dapr Resources
- **Workloads**: `App` (with `appId`, `appDirPath`, `command`, `appHealthCheckPath`, `containerImage`, `sdkLanguage` [`CSHARP`, `JAVA`, `NODE`, `PYTHON`, `RUST`], `repository`, `swaggerLink`), plus specialized subtypes `Actor`, `Jobs`, and `Workflow`.
- **App Configurations (`AppConfiguration`)**:
  - `AppAccessControl` (`AppPolicy`, `Operation` with HTTP/gRPC verb rules)
  - `APIAccessControl` (`API` allow/deny rules across 15 `APIType` values)
  - `LoggingConfiguration` (API logging, URL obfuscation, health-check omission)
  - `MetricsConfiguration` (latency buckets, HTTP cardinality, path matching, error codes)
  - `TracingConfiguration` (sampling rate, stdout, OpenTelemetry & Zipkin endpoints)
  - `MiddlewareConfiguration` (`HttpHandler` incoming/outgoing pipeline)
  - `NameResolutionConfiguration`
  - `SecretsAccessConfiguration` (`SecretsAccessList` per `SecretStore`)
  - `DeniedComponentsConfiguration`
- **Dapr Components (`Component`)**: `PubSub`, `Bindings`, `SecretStore`, `StateStore`, `ConfigurationStore`, `Locks`, `Cryptography`, `Middleware`, `Nameresolution`, and `Conversation`, with `SpecMetadata` supporting literal values, `secretKeyRef`, and `envRef`.
- **Subscriptions (`SubscriptionConfiguration`)**: `dapr.io/v2alpha1` subscriptions with `RouteRules` (default or CEL `match`), `deadLetterTopic`, `bulkSubscribe`, and `scopes`.
- **Resiliency (`ResiliencyConfiguration`)**: `ResiliencyPolicy` (`RetryPolicy` constant/exponential, `ResiliencyTimeout`, `CircuitBreakerPolicy`) and `ResiliencyTarget` (`APP`, `ACTOR`, `COMPONENT_INBOUND`, `COMPONENT_OUTBOUND`).
- **HTTP Endpoints (`HTTPEndPoint`)**: External `baseUrl`, headers, `clientTLS` (`rootCA`, `certificate`, `privateKey` via `secretKeyRef`), `auth`, and `scopes`.
---
## Development Setup
1. Install **Java 21**.
2. Install **Eclipse Modeling Tools** or **Obeo Designer**.
3. Import `daprdesigner`, `daprdesigner.edit`, and `daprdesigner.editor` as existing Eclipse projects (**File → Import → Existing Projects into Workspace**).
4. If you modify `daprdesigner/model/daprdesigner.emf`, regenerate `daprdesigner.ecore`, reload `daprdesigner.genmodel`, and run **Generate Model / Edit / Editor Code**.
5. For the graphical Sirius diagrams and Acceleo YAML generators, also import the projects from [`daprtools/odesign`](https://github.com/daprtools/odesign).
---
## License & Credits
- Licensed under the **Apache License, Version 2.0**.
- Created by [RKVS Raman](https://github.com/rkvsraman).

