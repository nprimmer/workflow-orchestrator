# Workflow Orchestrator

A modern, lightweight workflow orchestration tool designed as an alternative to Argo Workflows.

## Project Status

🚧 **In Planning** - This project is currently in the initial planning phase.

## Overview

Workflow Orchestrator is a container-native workflow engine that enables you to orchestrate parallel jobs and complex workflows. It provides a simple, declarative way to define multi-step workflows with dependencies, artifacts, and error handling.

### Key Design Goals

- **Simple & Lightweight**: Easy to deploy and use, minimal dependencies
- **Container-Native**: All workflow steps run in containers
- **Flexible Deployment**: Run standalone, in Docker, or on Kubernetes
- **Declarative**: Define workflows using YAML/JSON
- **Developer-Friendly**: Rich CLI, REST API, and web UI

## Features

See [FEATURES_1.0.md](FEATURES_1.0.md) for a comprehensive list of planned features for the 1.0 release.

### Core Capabilities (Planned)

✨ **Workflow Patterns**
- Sequential and parallel execution
- DAG-based workflows with dependency management
- Conditional execution
- Template reusability

🔧 **Execution**
- Container and script templates
- Configurable retries and timeouts
- Resource limits and controls
- Workflow cancellation

📦 **Artifacts & Parameters**
- Pass data between workflow steps
- Input/output parameter templating
- Artifact compression and storage

🔍 **Observability**
- Real-time workflow status
- Log streaming
- Execution metrics
- Web UI for visualization

🛠️ **Interfaces**
- Comprehensive CLI
- REST API
- Basic web UI

## Quick Start (Coming Soon)

```bash
# Install
curl -sSL https://github.com/nprimmer/workflow-orchestrator/releases/latest/download/install.sh | bash

# Start the server
workflow-orchestrator server

# Submit a workflow
workflow-orchestrator submit my-workflow.yaml

# Watch workflow progress
workflow-orchestrator get my-workflow --watch

# View logs
workflow-orchestrator logs my-workflow
```

## Example Workflow (Draft Syntax)

```yaml
apiVersion: workflow.orchestrator.io/v1
kind: Workflow
metadata:
  name: data-pipeline
spec:
  parameters:
    - name: input-file
      value: data.csv

  templates:
    - name: main
      dag:
        tasks:
          - name: download
            template: download-data

          - name: process
            template: process-data
            dependencies: [download]
            arguments:
              artifacts:
                - name: input
                  from: "{{tasks.download.outputs.artifacts.data}}"

          - name: upload
            template: upload-results
            dependencies: [process]

    - name: download-data
      container:
        image: alpine:latest
        command: [sh, -c]
        args: ["wget -O /output/data.csv {{workflow.parameters.input-file}}"]
        outputs:
          artifacts:
            - name: data
              path: /output/data.csv

    - name: process-data
      script:
        image: python:3.11
        command: [python]
        source: |
          import pandas as pd
          df = pd.read_csv('/input/data.csv')
          # Processing logic
          df.to_csv('/output/results.csv')
        inputs:
          artifacts:
            - name: input
              path: /input/data.csv
        outputs:
          artifacts:
            - name: results
              path: /output/results.csv
```

## Architecture (Planned)

```
┌─────────────────────────────────────────────────────┐
│                   CLI / Web UI / API                │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│              Workflow Controller                     │
│  - Workflow submission & validation                  │
│  - State management                                  │
│  - Scheduling & orchestration                        │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│              Execution Engine                        │
│  - DAG resolution                                    │
│  - Task execution                                    │
│  - Container runtime interface                       │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│         Storage Layer (State & Artifacts)            │
│  - Workflow state (SQLite/PostgreSQL)                │
│  - Artifacts (filesystem/S3)                         │
│  - Logs                                              │
└──────────────────────────────────────────────────────┘
```

## Development

### Technology Stack

- **Language**: Go
- **Database**: SQLite (default), PostgreSQL (optional)
- **Container Runtime**: Docker API
- **API**: REST with OpenAPI specification
- **CLI**: Cobra framework
- **Web UI**: Modern JavaScript framework (TBD)

### Project Structure (Planned)

```
workflow-orchestrator/
├── cmd/                    # CLI commands
├── pkg/
│   ├── api/               # REST API server
│   ├── controller/        # Workflow controller
│   ├── executor/          # Task execution engine
│   ├── storage/           # Storage interfaces
│   ├── workflow/          # Workflow definitions & parser
│   └── ui/                # Web UI assets
├── examples/              # Example workflows
├── docs/                  # Documentation
└── tests/                 # Integration tests
```

## Roadmap

### Phase 1: Planning (Current)
- [x] Define feature requirements
- [ ] Finalize architecture design
- [ ] Create detailed technical specifications

### Phase 2: Core Development
- [ ] Workflow parser and validator
- [ ] Execution engine
- [ ] State management
- [ ] Container runtime integration

### Phase 3: Interfaces
- [ ] CLI development
- [ ] REST API
- [ ] Basic web UI

### Phase 4: Polish & Release
- [ ] Testing and bug fixes
- [ ] Documentation
- [ ] Performance optimization
- [ ] 1.0 release

## Contributing

Contributions are welcome! This project is in early stages, so now is a great time to get involved.

## License

TBD

## Comparison with Argo Workflows

| Feature | Argo Workflows | Workflow Orchestrator |
|---------|---------------|----------------------|
| Kubernetes Native | Required | Optional |
| Deployment Complexity | Medium-High | Low |
| Learning Curve | Steep | Gentle |
| Workflow Syntax | Complex | Simple |
| Standalone Mode | No | Yes |
| Container Runtime | Kubernetes only | Docker/Kubernetes |
| Web UI | Advanced | Basic |
| Community | Large | New |

## Contact

- GitHub Issues: For bug reports and feature requests
- Discussions: For questions and community discussion

---

*Project created on 2025-11-04*
