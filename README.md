# Workflow Orchestrator

A complete, drop-in replacement for Argo Workflows 3.6.5 - Kubernetes-native workflow orchestration for the cloud.

## Project Status

🚧 **In Planning** - This project is currently in the initial planning phase.

**Goal**: Build a 100% compatible replacement for Argo Workflows 3.6.5 with complete feature parity.

## Overview

Workflow Orchestrator is a Kubernetes-native workflow engine that enables you to orchestrate parallel jobs and complex workflows as Kubernetes CRDs (Custom Resource Definitions). It provides a powerful, declarative way to define multi-step workflows with dependencies, artifacts, and enterprise-grade features.

### Key Design Goals

- **100% Argo Workflows Compatible**: Complete drop-in replacement for Argo Workflows 3.6.5
- **Kubernetes-Native**: Built as Custom Resource Definitions (CRDs)
- **Production-Ready**: Enterprise-grade reliability, security, and scalability
- **Feature Complete**: All Argo Workflows features included in 1.0
- **Container-Native**: All workflow steps run as Kubernetes pods

## Features

See [FEATURES_1.0.md](FEATURES_1.0.md) for the comprehensive list of 1.0 features - includes **every** feature from Argo Workflows 3.6.5.

### Core Capabilities

🎯 **Custom Resource Definitions**
- Workflow, WorkflowTemplate, ClusterWorkflowTemplate
- CronWorkflow (scheduled workflows)
- WorkflowEventBinding (event-driven workflows)

✨ **Workflow Patterns**
- Steps and DAG-based execution
- Nested workflows and recursion
- Loops (withItems, withParam, withSequence)
- Conditional execution (when clauses)

🔧 **Template Types**
- Container and Script templates
- Resource templates (Kubernetes resources)
- Suspend/Resume templates
- HTTP templates
- Plugin templates
- ContainerSet templates

📦 **Artifact Management**
- S3, GCS, Azure Blob, Artifactory
- Git, HTTP, HDFS, OSS (Alibaba)
- Artifact passing between steps
- Large file support

🔄 **Advanced Execution Control**
- Retry with backoff strategies
- Timeouts at all levels
- Lifecycle hooks and exit handlers
- Memoization and caching
- Synchronization (mutexes and semaphores)

🔒 **Security & Access Control**
- SSO integration (OAuth2/OIDC)
- Kubernetes RBAC
- Namespace-level RBAC delegation
- Pod security policies
- Secrets management

📊 **Observability**
- Prometheus metrics (built-in and custom)
- OpenTelemetry support
- Real-time log streaming
- Workflow archiving (PostgreSQL/MySQL)
- Resource usage tracking

🖥️ **User Interfaces**
- Full-featured Web UI (React-based)
- Comprehensive CLI (argo)
- REST and gRPC APIs
- Python, Java, and Go SDKs

⚡ **Performance & Scalability**
- Handle 1000+ concurrent workflows
- Horizontal controller scaling
- Leader election for HA
- Efficient large workflow handling

## Quick Start (Coming Soon)

```bash
# Install CRDs
kubectl create namespace argo
kubectl apply -n argo -f https://raw.githubusercontent.com/nprimmer/workflow-orchestrator/main/manifests/install.yaml

# Submit a workflow
argo submit -n argo --watch https://raw.githubusercontent.com/nprimmer/workflow-orchestrator/main/examples/hello-world.yaml

# List workflows
argo list -n argo

# View logs
argo logs -n argo @latest

# Access the UI
kubectl -n argo port-forward deployment/argo-server 2746:2746
# Then visit: https://localhost:2746
```

## Example Workflow

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  generateName: dag-example-
spec:
  entrypoint: main

  arguments:
    parameters:
      - name: message
        value: "Hello World"

  templates:
    - name: main
      dag:
        tasks:
          - name: fetch-data
            template: fetch
            arguments:
              parameters:
                - name: url
                  value: "https://api.example.com/data"

          - name: process
            template: process-data
            dependencies: [fetch-data]
            arguments:
              artifacts:
                - name: input
                  from: "{{tasks.fetch-data.outputs.artifacts.data}}"

          - name: notify
            template: send-notification
            dependencies: [process]
            arguments:
              parameters:
                - name: result
                  value: "{{tasks.process.outputs.parameters.result}}"

    - name: fetch
      inputs:
        parameters:
          - name: url
      container:
        image: curlimages/curl:latest
        command: [sh, -c]
        args: ["curl -o /tmp/data.json {{inputs.parameters.url}}"]
      outputs:
        artifacts:
          - name: data
            path: /tmp/data.json
            s3:
              key: "{{workflow.name}}/data.json"

    - name: process-data
      inputs:
        artifacts:
          - name: input
            path: /data/input.json
      script:
        image: python:3.11
        command: [python]
        source: |
          import json
          with open('/data/input.json') as f:
              data = json.load(f)
          result = len(data.get('items', []))
          print(f"Processed {result} items")
          # Output parameter
          with open('/tmp/result.txt', 'w') as f:
              f.write(str(result))
      outputs:
        parameters:
          - name: result
            valueFrom:
              path: /tmp/result.txt

    - name: send-notification
      inputs:
        parameters:
          - name: result
      http:
        url: https://hooks.slack.com/services/XXX/YYY/ZZZ
        method: POST
        body: |
          {"text": "Workflow completed! Processed {{inputs.parameters.result}} items"}
        headers:
          - name: Content-Type
            value: application/json
```

## Architecture

```
┌─────────────────────────────────────────────────────┐
│              Kubernetes API Server                   │
│  (Workflow, WorkflowTemplate, CronWorkflow CRDs)    │
└─────────────────────┬───────────────────────────────┘
                      │
        ┌─────────────┴─────────────┐
        │                           │
┌───────▼────────┐         ┌────────▼──────────┐
│  Workflow      │         │   Argo Server     │
│  Controller    │         │   (API & UI)      │
│                │         │                   │
│ - Watch CRDs   │         │ - REST/gRPC API   │
│ - Reconcile    │         │ - Web UI          │
│ - Create Pods  │         │ - SSO/Auth        │
│ - Track Status │         │ - Webhooks        │
└───────┬────────┘         └────────┬──────────┘
        │                           │
        │    ┌──────────────────────┘
        │    │
┌───────▼────▼───────────────────────────────────────┐
│            Kubernetes Cluster                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │ Workflow │  │ Workflow │  │ Workflow │         │
│  │  Pod 1   │  │  Pod 2   │  │  Pod N   │         │
│  │          │  │          │  │          │         │
│  │ Emissary │  │ Emissary │  │ Emissary │         │
│  │ Executor │  │ Executor │  │ Executor │         │
│  └──────────┘  └──────────┘  └──────────┘         │
└─────────────────────────────────────────────────────┘
         │              │              │
         └──────────────┴──────────────┘
                       │
         ┌─────────────▼─────────────┐
         │   External Services       │
         │                           │
         │ - Artifact Repos (S3/GCS) │
         │ - Archive DB (Postgres)   │
         │ - Metrics (Prometheus)    │
         └───────────────────────────┘
```

### Components

**Workflow Controller**
- Watches Workflow CRDs and reconciles desired state
- Creates and monitors workflow pods
- Manages workflow lifecycle and status
- Handles retries, timeouts, and garbage collection
- Leader election for high availability

**Argo Server**
- REST and gRPC APIs for workflow management
- Web UI for visualization and management
- SSO/RBAC authentication and authorization
- Webhook event handling
- Archive workflow queries

**Emissary Executor**
- Sidecar process in workflow pods
- Manages artifact upload/download
- Captures outputs and logs
- No Kubernetes API calls (secure and fast)

## Technology Stack

- **Language**: Go 1.20+
- **Framework**: Kubernetes controller-runtime
- **CRDs**: Custom Resource Definitions (argoproj.io/v1alpha1)
- **Database**: PostgreSQL 9.4+ or MySQL 5.7.8+ (for archiving)
- **Container Runtime**: Kubernetes CRI-compatible
- **API**: REST (gRPC-gateway) + gRPC (Protocol Buffers)
- **Web UI**: React + TypeScript
- **CLI**: Cobra + Viper
- **Metrics**: Prometheus + OpenTelemetry
- **Authentication**: OAuth2/OIDC

## Project Structure

```
workflow-orchestrator/
├── cmd/
│   ├── controller/         # Workflow controller
│   ├── server/             # Argo server
│   └── cli/                # argo CLI
├── pkg/
│   ├── apis/
│   │   └── workflow/       # CRD definitions
│   ├── controller/         # Controller reconciliation logic
│   ├── executor/           # Emissary executor
│   │   ├── emissary/
│   │   └── pns/
│   ├── server/             # API server implementation
│   │   ├── api/            # REST/gRPC handlers
│   │   └── auth/           # SSO/RBAC
│   ├── artifacts/          # Artifact repository implementations
│   │   ├── s3/
│   │   ├── gcs/
│   │   ├── azure/
│   │   └── ...
│   ├── workflow/           # Workflow execution engine
│   │   ├── dag/
│   │   ├── steps/
│   │   ├── template/
│   │   └── sync/           # Mutex/semaphore
│   ├── archive/            # Workflow archiving
│   └── metrics/            # Prometheus metrics
├── ui/                     # React web UI
├── manifests/              # Kubernetes manifests
│   ├── base/
│   ├── cluster-install/
│   ├── namespace-install/
│   └── quick-start/
├── sdks/
│   ├── python/
│   ├── java/
│   └── go/
├── examples/               # 100+ example workflows
├── docs/                   # Documentation
└── test/
    ├── e2e/                # End-to-end tests
    └── fixtures/           # Test workflows
```

## Compatibility

### Argo Workflows 3.6.5 Drop-In Replacement

✅ **100% CRD Compatibility**
- Same API group: `argoproj.io/v1alpha1`
- Identical resource definitions
- All fields supported

✅ **CLI Compatibility**
- All `argo` commands
- Same flags and options
- Identical output formats

✅ **API Compatibility**
- REST API endpoints
- gRPC services
- Same authentication methods

✅ **Migration Path**
- Existing workflows run unchanged
- No YAML modifications needed
- Side-by-side installation possible

## Roadmap

### Phase 1: Foundation (Weeks 1-10)
- [x] Define complete feature requirements
- [ ] CRD definitions (Workflow, WorkflowTemplate, etc.)
- [ ] Basic controller reconciliation loop
- [ ] Emissary executor implementation
- [ ] Container template support
- [ ] Simple workflow execution (Steps and DAG)

### Phase 2: Core Features (Weeks 11-18)
- [ ] All template types (Script, Resource, HTTP, Suspend, ContainerSet)
- [ ] Artifact management (S3, GCS, Azure)
- [ ] Parameter passing and templating
- [ ] Retry and timeout logic
- [ ] Lifecycle hooks and exit handlers

### Phase 3: Advanced Execution (Weeks 19-26)
- [ ] Synchronization (mutexes and semaphores)
- [ ] Memoization and caching
- [ ] Loops (withItems, withParam, withSequence)
- [ ] Conditional execution
- [ ] Daemon steps and sidecars

### Phase 4: Storage & Persistence (Weeks 27-32)
- [ ] Workflow archive (PostgreSQL/MySQL)
- [ ] Volume management
- [ ] All artifact repositories (Git, HTTP, OSS, HDFS, Artifactory)
- [ ] Pod and workflow GC strategies

### Phase 5: API & Server (Weeks 33-40)
- [ ] REST and gRPC APIs
- [ ] SSO integration (OAuth2/OIDC)
- [ ] RBAC with namespace delegation
- [ ] Argo Server implementation
- [ ] Webhook events

### Phase 6: Web UI (Weeks 41-48)
- [ ] React-based UI
- [ ] Workflow list and detail views
- [ ] DAG visualization
- [ ] Real-time log streaming
- [ ] Workflow submission and management

### Phase 7: CLI & SDKs (Weeks 49-52)
- [ ] Complete `argo` CLI
- [ ] Shell completions
- [ ] Python SDK
- [ ] Java SDK
- [ ] Go SDK

### Phase 8: Scheduled & Event-Driven (Weeks 53-58)
- [ ] CronWorkflow implementation
- [ ] WorkflowEventBinding
- [ ] Multiple schedules support
- [ ] Timezone handling

### Phase 9: Observability (Weeks 59-64)
- [ ] Prometheus metrics (built-in and custom)
- [ ] OpenTelemetry integration
- [ ] Resource usage tracking
- [ ] Custom metric emission

### Phase 10: Polish & Release (Weeks 65-70)
- [ ] Comprehensive testing (unit, integration, e2e)
- [ ] Performance optimization
- [ ] Security hardening
- [ ] Complete documentation
- [ ] Migration tools
- [ ] 1.0 Release

**Total Timeline**: 10-14 months to feature-complete 1.0 release

## Development

### Prerequisites

- Go 1.20+
- Kubernetes cluster (1.24+)
- kubectl configured
- Docker or Podman

### Build

```bash
# Clone repository
git clone https://github.com/nprimmer/workflow-orchestrator.git
cd workflow-orchestrator

# Build controller
make controller

# Build server
make server

# Build CLI
make cli

# Build all
make all
```

### Testing

```bash
# Unit tests
make test

# Integration tests
make test-integration

# E2E tests
make test-e2e

# Install to cluster
make install

# Run locally (development)
make run-controller
make run-server
```

## Contributing

Contributions are welcome! This is a massive undertaking and we need help.

### How to Contribute

1. Check the [FEATURES_1.0.md](FEATURES_1.0.md) for unclaimed features
2. Open an issue to discuss your approach
3. Fork and create a feature branch
4. Write tests
5. Submit a pull request

### Areas Needing Help

- Core controller logic
- Executor implementations
- Artifact repository drivers
- UI components
- Documentation
- Testing
- Examples

## License

TBD (likely Apache 2.0 to match Argo Workflows)

## Why Build This?

**Learning and Innovation**
- Deep dive into Kubernetes controllers and CRDs
- Understand complex distributed systems
- Explore Go and cloud-native architectures

**Potential Improvements**
- Cleaner codebase with modern Go practices
- Better performance optimizations
- Enhanced developer experience
- Modular architecture for easier contributions

**Community Alternative**
- Provide choice in the ecosystem
- Drive innovation through competition
- Foster knowledge sharing

## Acknowledgments

This project is inspired by and aims for compatibility with [Argo Workflows](https://github.com/argoproj/argo-workflows), an outstanding project by the Argo community. We are grateful for their innovation in the workflow orchestration space.

## Contact

- **GitHub Issues**: For bug reports and feature requests
- **Discussions**: For questions and community discussion
- **Email**: TBD

---

*Project initiated: 2025-11-04*
*Target: Complete Argo Workflows 3.6.5 replacement by 2026*
