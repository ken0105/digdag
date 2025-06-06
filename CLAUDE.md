# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Essential Development Commands

### Building and Running
```bash
# Build the project
./gradlew build

# Build CLI executable (creates pkg/digdag-VERSION.jar)
./gradlew cli

# Run local server with in-memory database
./gradlew runServer
# Or: java -jar pkg/digdag-*.jar server -m

# Build without UI (faster)
./gradlew cli -PwithoutUi
```

### Testing
```bash
# Run all tests
./gradlew check

# Run specific test
CI_ACCEPTANCE_TEST=true ./gradlew digdag-tests:test --info --tests acceptance.BuiltInVariablesIT

# Run with PostgreSQL instead of H2
export DIGDAG_TEST_POSTGRESQL="$(cat config/test_postgresql.properties)"
./gradlew test
```

### UI Development
```bash
cd digdag-ui/
npm ci          # Install dependencies
npm run dev     # Development server at http://localhost:9000
npm run build   # Production build
npm run test    # Run tests
```

### Code Quality
```bash
./gradlew spotbugsMain spotbugsTest  # Static analysis
./gradlew jacocoTestReport           # Coverage report
```

## Architecture Overview

Digdag is a workflow orchestration engine with a modular architecture:

### Core Modules
- **digdag-spi**: Service Provider Interface - defines plugin contracts and core abstractions
- **digdag-core**: Workflow execution engine, state management, and core services
- **digdag-server**: REST API server implementing the HTTP endpoints
- **digdag-cli**: Command-line interface
- **digdag-standards**: Built-in operators (sh>, py>, pg>, etc.)
- **digdag-ui**: React-based web interface

### Key Architectural Patterns

1. **Dependency Injection**: Uses Google Guice throughout for IoC
2. **Plugin Architecture**: Extensible via operators, storage providers, and authenticators
3. **Repository Pattern**: Consistent Store/StoreManager patterns for data access
4. **State Machine**: Workflow tasks follow states: BLOCKED → READY → RUNNING → SUCCESS/ERROR

### Workflow Execution Model

1. Workflows are compiled into Task DAGs (Directed Acyclic Graphs)
2. **Session**: Planned execution instance
3. **Attempt**: Actual execution of a session
4. **Agent**: Executes tasks (can be local or distributed)
5. Tasks support dynamic generation (loops, conditionals)

### Database Schema

Supports PostgreSQL and H2 with tables for:
- Projects, revisions, workflow definitions
- Sessions, attempts, tasks with dependencies
- Schedules for recurring workflows
- Encrypted secrets storage
- Task queue for distribution

### Plugin System

Three types of plugins:
1. **Operators**: Task executors implementing OperatorFactory/Operator
2. **Storage**: Abstract file storage (S3, GCS, local)
3. **Authenticators**: Pluggable authentication mechanisms

Plugins run in isolated classloaders for safety.

### Key Design Principles

- **Idempotent Operations**: Uses session_time for unique runs
- **At-least-once Execution**: Task queue with heartbeat mechanism
- **Workspace Isolation**: Each task runs in isolated directory
- **Comprehensive Logging**: Structured logs with pluggable storage
- **Multi-tenancy Ready**: Built-in access control abstractions