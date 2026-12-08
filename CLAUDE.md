# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LangGraph is a low-level orchestration framework for building, managing, and deploying long-running, stateful AI agents. It's built by LangChain Inc and provides durable execution, human-in-the-loop capabilities, comprehensive memory management, and production-ready deployment options.

## Development Commands

### Root Level Commands (from project root)
```bash
# Install dependencies for all projects
make install

# Run linting for all projects
make lint

# Format all projects
make format

# Run tests for all projects
make test

# Lock dependencies
make lock

# Lock and upgrade dependencies
make lock-upgrade
```

### Core Library Commands (from libs/langgraph/)
```bash
# Install dependencies with uv
uv sync --frozen --all-extras --all-packages --group dev

# Run tests (includes starting required services)
make test                              # Run all tests
make test TEST=tests/test_pregel.py    # Run specific test file
make test_parallel                     # Run tests in parallel
make test_watch                        # Run tests in watch mode

# Linting and formatting
make lint          # Run ruff and mypy
make format        # Format code with ruff
make spell_check   # Check spelling
make spell_fix     # Fix spelling errors

# Run a specific test without Docker services (for CI or environments without Docker)
NO_DOCKER=true make test

# Coverage
make coverage      # Run tests with coverage report

# Benchmarking
make benchmark     # Run benchmarks (rigorous)
make benchmark-fast # Run fast benchmarks
```

### Testing Individual Libraries
Each library under `libs/` has its own Makefile with similar commands:
- `libs/checkpoint/`
- `libs/checkpoint-postgres/`
- `libs/checkpoint-sqlite/`
- `libs/prebuilt/`
- `libs/cli/`
- `libs/sdk-py/`

## Code Architecture

### Core Components (`libs/langgraph/langgraph/`)

1. **Graph Building** (`graph/`)
   - `StateGraph`: Main graph abstraction for stateful workflows
   - `MessageGraph`: Specialized for chat/message applications  
   - Node and edge definitions with START and END special nodes

2. **Execution Engine** (`pregel/`)
   - Pregel-based execution model for distributed graph processing
   - Handles parallel node execution and state management
   - Streaming, interrupts, and durability controls

3. **State Channels** (`channels/`)
   - Different channel types for state flow: LastValue, Topic, EphemeralValue, etc.
   - Manages how data flows between graph nodes

4. **Checkpointing** (`libs/checkpoint/`)
   - Base abstractions for persistence
   - Checkpoint snapshots with versioning
   - Store system for long-term key-value storage

5. **Prebuilt Components** (`libs/prebuilt/`)
   - `create_react_agent`: High-level ReAct agent builder
   - `ToolNode`: Tool execution handling
   - Common patterns and utilities

### Key Abstractions

1. **State Management**
   - Use Pydantic models or TypedDict for state schemas
   - Reducers for merging state updates (e.g., `add_messages`)
   - Managed values for runtime context

2. **Graph Construction Pattern**
   ```python
   from langgraph.graph import StateGraph, END, START
   
   graph = StateGraph(StateSchema)
   graph.add_node("node_name", node_function)
   graph.add_edge(START, "node_name")
   graph.add_conditional_edges("node_name", condition_func)
   ```

3. **Checkpoint Implementations**
   - SQLite: `libs/checkpoint-sqlite/`
   - PostgreSQL: `libs/checkpoint-postgres/`
   - Memory (for testing): Built into base checkpoint

4. **Platform Integration**
   - CLI (`libs/cli/`): Deployment and management
   - SDK (`libs/sdk-py/`): Client for remote execution
   - LangGraph Platform/Cloud deployment support

## Testing Approach

- Tests use pytest with extensive fixtures
- Docker Compose for services (PostgreSQL, Redis) 
- Snapshot testing with syrupy for complex outputs
- Separate unit and integration tests
- Mock LLM responses using fake chat models in tests

## Important Notes

- This is a monorepo with multiple interconnected packages
- Uses `uv` for Python dependency management
- Heavy use of async/await patterns throughout
- Integrates with LangChain ecosystem but can be used standalone
- Focus on durable, long-running workflows with state persistence