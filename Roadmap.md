# Dapr Roadmap

This is the tentative roadmap for Dapr.

## Themes

- **Production ready** - working towards general availability
- **Comprehensive component set** - for all major backing services on each platform
- **Spans cloud and edge** - universal namespace and routing across multi-cloud and edge
- **Pluggable**- loosely coupled pluggable services

### Pluggable services or components under consideration
- Distributed-lock
- Leader election
- Retry and circuit-breaking mechanisms
- Service Registries

### Components
See Community Components Contrib Roadmap.

### Secrets
- ~~Code level secrets API~~

### Diagnostics and tracing
- ~~Define exporters as Components~~

## Actor Runtime
- Event-driven Actor activation
- Certification of additional state stores

## SDKs and frameworks

| Language/Framework    | Protobuf Client       | Actor Framework |
|-----------------------|-----------------------|-----------------|
| Go                    | Oct 19                | Q1 2020         |
| Python                | Oct 19                | Nov 2019        |
| JavaScript/Typescript | Oct 19                | Q1 2020         |
| ~~Dotnet Core/C#~~        | Oct 19                | Nov 2019        |
| ~~Java/Scala~~            | Oct 19                | Q1 2020         |
| Ruby                  | Oct 19                | Q1 2020         |
| C++                   | Oct 19                | Q2 2020         |
| Rust                  | Oct 19 - Experimental |                 |

## Integration with other frameworks

### ASP.NET Core
- ~~Stateful ASP.NET Core Controllers~~
- ~~Pub/Sub capability for ASP.NET Core Controllers~~