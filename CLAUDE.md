# OpenCode - AI Assistant Development Guide

**For:** AI Assistants (Claude, GPT, etc.) working on the OpenCode codebase
**Last Updated:** 2025-11-17
**Repository:** github.com/opencode-ai/opencode

---

## Purpose of This Document

This guide helps AI assistants understand the OpenCode codebase structure, conventions, and workflows to provide effective assistance with development tasks. Read this before making changes to ensure consistency with project architecture and standards.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Architectural Patterns](#key-architectural-patterns)
4. [Development Workflows](#development-workflows)
5. [Code Conventions](#code-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Tool Reference](#tool-reference)
9. [Important Files](#important-files)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What is OpenCode?

OpenCode is a terminal-based AI coding assistant built in Go that provides:
- Interactive TUI using Bubble Tea framework
- Multi-provider AI support (OpenAI, Anthropic, Google, AWS, etc.)
- Comprehensive tool system for AI to interact with files and shell
- Session management with SQLite persistence
- LSP and MCP protocol integration
- Both interactive and non-interactive (CLI) modes

### Technology Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Language | Go 1.24.0+ | Core implementation |
| TUI Framework | Bubble Tea | Terminal user interface |
| CLI Framework | Cobra | Command-line parsing |
| Database | SQLite | Session/message persistence |
| Query Builder | sqlc | Type-safe SQL queries |
| Migrations | Goose | Database schema versioning |
| Config | Viper | Configuration management |
| AI Providers | Multiple SDKs | Anthropic, OpenAI, Google, AWS |
| Protocols | MCP, LSP | External tool integration, language servers |

### Project Status

- **Development Stage:** Early (pre-1.0)
- **API Stability:** Breaking changes possible
- **Test Coverage:** Low (~4 test files, needs improvement)
- **Production Ready:** No (use at own risk)

---

## Codebase Structure

### High-Level Directory Layout

```
opencode/
├── cmd/                   # CLI commands and entry points
├── internal/              # Core application code (not importable)
│   ├── app/              # Main application service
│   ├── config/           # Configuration loading/management
│   ├── db/               # Database layer (SQLite)
│   ├── llm/              # LLM provider abstraction & tools
│   ├── tui/              # Terminal UI components
│   ├── lsp/              # Language Server Protocol client
│   ├── session/          # Session management
│   └── [other modules]   # Supporting modules
├── scripts/              # Helper scripts
├── main.go               # Application entry point
└── [config files]        # Go mod, schema, goreleaser, etc.
```

### Core Modules Explained

#### `/cmd` - Command Line Interface
- **`root.go`**: Main Cobra command setup
- **`schema/`**: JSON schema generator for config validation

**Key Conventions:**
- Use Cobra for all CLI commands
- Flags should have both short and long forms
- All commands should have help text

#### `/internal/app` - Application Service
- Main application orchestrator
- Coordinates TUI, LLM agents, sessions, and database
- Entry point for both interactive and non-interactive modes

**Key Files:**
- Application initialization and lifecycle
- Event handling between components

#### `/internal/config` - Configuration Management
- Uses Viper for multi-source configuration (env vars, files, defaults)
- JSON Schema validation at `opencode-schema.json`
- Configuration precedence: CLI flags > env vars > config file > defaults

**Key Files:**
- Configuration struct definitions
- Loading and validation logic
- Provider configuration management

**Convention:** All configuration changes should update the JSON schema

#### `/internal/db` - Database Layer
- SQLite database for sessions, messages, file history
- Uses `sqlc` for type-safe query generation
- Uses `goose` for migrations

**Structure:**
```
db/
├── migrations/          # Goose SQL migration files
├── sql/                 # sqlc query definitions and generated code
│   ├── queries.sql     # Query definitions
│   └── [generated]/    # Type-safe Go code
└── db.go               # Database connection management
```

**Key Conventions:**
- All schema changes go through migrations (never modify db.go directly)
- Use sqlc for all queries (no raw SQL in business logic)
- Migration naming: `YYYYMMDDHHMMSS_description.sql`

**Commands:**
```bash
# Generate type-safe queries from SQL
sqlc generate

# Run migrations
goose -dir internal/db/migrations sqlite3 .opencode/opencode.db up
```

#### `/internal/llm` - LLM Integration Layer

**Critical Module:** This is the heart of AI integration.

```
llm/
├── agent/              # Agent orchestration and lifecycle
├── models/             # Model definitions and capabilities
├── prompt/             # Prompt engineering and templates
├── provider/           # AI provider implementations
│   ├── provider.go    # Provider interface
│   ├── anthropic.go   # Claude integration
│   ├── openai.go      # OpenAI/GPT integration
│   ├── gemini.go      # Google Gemini
│   ├── bedrock.go     # AWS Bedrock
│   ├── groq.go        # Groq
│   ├── azure.go       # Azure OpenAI
│   ├── openrouter.go  # OpenRouter
│   └── local.go       # Local/self-hosted
└── tools/              # Tool implementations
    ├── bash.go        # Shell command execution
    ├── glob.go        # File pattern matching
    ├── grep.go        # Content search
    ├── view.go        # File viewing
    ├── write.go       # File writing
    ├── edit.go        # File editing
    ├── patch.go       # Diff application
    ├── ls.go          # Directory listing
    ├── fetch.go       # URL fetching
    ├── diagnostics.go # LSP diagnostics
    └── [others]       # Additional tools
```

**Key Patterns:**

1. **Provider Interface Pattern**
   ```go
   type Provider interface {
       GenerateContent(ctx context.Context, req *Request) (*Response, error)
       SupportsStreaming() bool
       SupportsCaching() bool
       // ... other methods
   }
   ```

   All providers must implement this interface for consistency.

2. **Tool Registration Pattern**
   ```go
   // Tools are registered in a central registry
   // Each tool has a schema defining parameters
   ```

3. **Agent Orchestration**
   - Agents handle conversation flow
   - Pub/Sub events notify UI of updates
   - Permission system intercepts tool calls

**Adding a New Provider:**
1. Create `internal/llm/provider/newprovider.go`
2. Implement `Provider` interface
3. Add models to `internal/llm/models/models.go`
4. Update config struct and schema
5. Test with at least one model

**Adding a New Tool:**
1. Create `internal/llm/tools/toolname.go`
2. Define tool schema (parameters, description)
3. Implement tool execution logic
4. Register in tool registry
5. Add tests (see `ls_test.go` for example)

#### `/internal/tui` - Terminal UI

```
tui/
├── components/         # Reusable UI components
│   ├── dialog/        # Dialog boxes (permissions, model selection, etc.)
│   ├── editor/        # Text editor component
│   ├── messagelist/   # Chat message display
│   └── [others]
├── page/              # Full page compositions
│   ├── chat.go       # Main chat page
│   └── logs.go       # Logs page
├── theme/             # Theme management
├── styles/            # Styling definitions
├── layout/            # Layout utilities
└── util/              # UI utilities
```

**Key Framework:** Bubble Tea (Elm architecture)
- Model: State
- Update: Handle messages/events
- View: Render to terminal

**Convention:**
- Each component implements `tea.Model` interface
- Use `lipgloss` for all styling
- Theme colors should come from theme system, not hardcoded
- All keyboard shortcuts documented in README

#### `/internal/lsp` - Language Server Protocol

```
lsp/
├── client/            # LSP client implementation
├── watcher/           # File system watcher
└── lsp.go            # LSP manager
```

**Current State:**
- Full LSP protocol implemented
- Only diagnostics exposed to AI (TODO: expose more)
- File watcher monitors changes and notifies LSP servers

**Known TODOs:**
- Watcher exclusions hardcoded (should be configurable)
- Could expose completions, hover, definitions to AI

#### `/internal/session` - Session Management
- Creates and manages conversation sessions
- Handles auto-compact feature
- Persists to database

#### `/internal/permission` - Permission System
- Controls which tools AI can execute
- User approval required (or auto-approved in non-interactive mode)
- Per-session permission grants

---

## Key Architectural Patterns

### 1. Provider Pattern

**Purpose:** Abstract different AI providers behind common interface

**Example:**
```go
// All providers implement this
type Provider interface {
    GenerateContent(ctx context.Context, req *Request) (*Response, error)
}

// Business logic works with interface, not concrete types
func (a *Agent) Generate(ctx context.Context, prompt string) {
    response, err := a.provider.GenerateContent(ctx, buildRequest(prompt))
    // ...
}
```

**Benefits:**
- Easy to add new providers
- Swap providers at runtime
- Consistent error handling

### 2. Tool System Pattern

**Purpose:** Allow AI to execute external actions in controlled way

**Flow:**
1. AI requests tool execution
2. Permission system checks approval
3. Tool executes with provided parameters
4. Result returned to AI
5. AI incorporates result into response

**Example Tool:**
```go
type Tool struct {
    Name        string
    Description string
    Schema      Schema  // Parameters definition
    Execute     func(ctx context.Context, params map[string]any) (Result, error)
}
```

### 3. Pub/Sub Event Pattern

**Purpose:** Decouple agent from UI updates

**Flow:**
```
Agent publishes event → Event broker → Subscribers receive → UI updates
```

**Benefits:**
- Agent doesn't know about UI
- Multiple subscribers possible
- Easy to add logging, debugging

### 4. Database Abstraction

**Purpose:** Type-safe database access

**Pattern:**
```
SQL definition (queries.sql) → sqlc → Generated Go code → Business logic
```

**Benefits:**
- Compile-time SQL validation
- Type safety
- No ORM complexity

### 5. Configuration Layers

**Pattern:** Multi-source configuration with precedence

```
CLI flags (highest)
  ↓
Environment variables
  ↓
Config file
  ↓
Defaults (lowest)
```

---

## Development Workflows

### Adding a New Feature

1. **Plan**
   - Check if fits existing architecture
   - Identify affected modules
   - Consider backward compatibility

2. **Implement**
   - Follow existing patterns
   - Update configuration if needed
   - Add to appropriate module

3. **Test**
   - Write unit tests
   - Manual testing in TUI
   - Test non-interactive mode if relevant

4. **Document**
   - Update README if user-facing
   - Add godoc comments
   - Update JSON schema if config changes

5. **Commit**
   - Follow conventional commits format
   - Reference issues if applicable

### Adding a New AI Provider

**Steps:**

1. **Create Provider File**
   ```bash
   # Create internal/llm/provider/newprovider.go
   ```

2. **Implement Interface**
   ```go
   type NewProvider struct {
       apiKey string
       client *SomeSDKClient
   }

   func (p *NewProvider) GenerateContent(ctx context.Context, req *Request) (*Response, error) {
       // Implementation
   }

   // Implement other required methods
   ```

3. **Add Models**
   ```go
   // In internal/llm/models/models.go
   var NewProviderModels = []Model{
       {
           ID:              "provider.model-name",
           Name:            "Model Name",
           Provider:        "newprovider",
           MaxTokens:       100000,
           SupportsCaching: true,
       },
   }
   ```

4. **Update Configuration**
   ```go
   // In internal/config/config.go
   type Config struct {
       // ...
       Providers ProviderConfig
   }

   type ProviderConfig struct {
       // ...
       NewProvider *ProviderSettings `mapstructure:"newprovider"`
   }
   ```

5. **Update JSON Schema**
   ```bash
   # Run schema generator
   go run cmd/schema/main.go > opencode-schema.json
   ```

6. **Test**
   ```bash
   # Set API key
   export NEWPROVIDER_API_KEY="..."

   # Run OpenCode
   go run main.go

   # Try selecting new provider's models
   ```

7. **Document**
   - Add to README "Supported AI Models" section
   - Add environment variable to table
   - Update example config

### Adding a New Tool

**Steps:**

1. **Create Tool File**
   ```bash
   # Create internal/llm/tools/newtool.go
   ```

2. **Define Tool Schema**
   ```go
   var NewToolSchema = Schema{
       Name:        "new_tool",
       Description: "What this tool does",
       Parameters: []Parameter{
           {
               Name:        "param1",
               Type:        "string",
               Description: "What this parameter does",
               Required:    true,
           },
       },
   }
   ```

3. **Implement Execution Logic**
   ```go
   func (t *NewTool) Execute(ctx context.Context, params map[string]any) (Result, error) {
       // Extract parameters
       param1, ok := params["param1"].(string)
       if !ok {
           return nil, fmt.Errorf("param1 must be a string")
       }

       // Do work
       result := doSomething(param1)

       // Return result
       return &ToolResult{
           Content: result,
           Success: true,
       }, nil
   }
   ```

4. **Register Tool**
   ```go
   // In tool registry initialization
   registry.Register(&NewTool{})
   ```

5. **Add Tests**
   ```go
   // Create internal/llm/tools/newtool_test.go
   func TestNewTool(t *testing.T) {
       tool := &NewTool{}
       result, err := tool.Execute(context.Background(), map[string]any{
           "param1": "test",
       })
       assert.NoError(t, err)
       assert.NotNil(t, result)
   }
   ```

6. **Document**
   - Add to README "AI Assistant Tools" section
   - Include parameter descriptions

### Database Schema Changes

**Critical:** Always use migrations, never modify database directly

**Steps:**

1. **Create Migration**
   ```bash
   # Create new migration file
   goose -dir internal/db/migrations create descriptive_name sql
   ```

2. **Write Migration**
   ```sql
   -- +goose Up
   ALTER TABLE sessions ADD COLUMN new_field TEXT;

   -- +goose Down
   ALTER TABLE sessions DROP COLUMN new_field;
   ```

3. **Update Queries**
   ```sql
   -- In internal/db/sql/queries.sql
   -- name: GetSessionWithNewField :one
   SELECT id, name, new_field FROM sessions WHERE id = ?;
   ```

4. **Generate Code**
   ```bash
   sqlc generate
   ```

5. **Update Business Logic**
   ```go
   // Use generated code
   session, err := db.GetSessionWithNewField(ctx, sessionID)
   ```

6. **Test Migration**
   ```bash
   # On test database
   goose -dir internal/db/migrations sqlite3 test.db up
   goose -dir internal/db/migrations sqlite3 test.db down
   ```

### Building and Testing

**Build:**
```bash
# Development build
go build -o opencode

# Run
./opencode

# With debug logging
./opencode -d

# Non-interactive mode
./opencode -p "explain Go context"
```

**Testing:**
```bash
# Run all tests
go test ./...

# Run specific test
go test -v ./internal/llm/tools -run TestLs

# With coverage
go test -cover ./...

# Generate coverage report
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

**Linting:**
```bash
# Install golangci-lint
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest

# Run linter
golangci-lint run
```

---

## Code Conventions

### Go Style

1. **Follow Standard Go Conventions**
   - Use `gofmt` (automatic with most editors)
   - Follow [Effective Go](https://golang.org/doc/effective_go.html)
   - Use [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)

2. **Naming Conventions**
   - Interfaces: Descriptive nouns (e.g., `Provider`, `Tool`, `Session`)
   - Constructors: `New*` (e.g., `NewAgent`, `NewProvider`)
   - Getters: Don't use `Get` prefix (e.g., `Name()` not `GetName()`)
   - Setters: Use `Set` prefix (e.g., `SetName()`)

3. **Error Handling**
   ```go
   // Good: Wrap errors with context
   if err != nil {
       return fmt.Errorf("failed to load config: %w", err)
   }

   // Bad: Generic errors
   if err != nil {
       return err
   }
   ```

4. **Documentation**
   ```go
   // Good: Exported functions have godoc comments

   // GenerateContent sends a prompt to the AI provider and returns the response.
   // It handles streaming if supported by the provider.
   func (p *Provider) GenerateContent(ctx context.Context, req *Request) (*Response, error) {
       // ...
   }
   ```

5. **Context Usage**
   - Always pass context as first parameter
   - Use `context.Background()` at entry points
   - Propagate context through call chains
   - Check `ctx.Done()` in long-running operations

### Project-Specific Conventions

1. **Imports Grouping**
   ```go
   import (
       // Standard library
       "context"
       "fmt"

       // External dependencies
       "github.com/charmbracelet/bubbletea"

       // Internal packages
       "github.com/opencode-ai/opencode/internal/config"
   )
   ```

2. **Configuration**
   - All config fields must have mapstructure tags
   - Update JSON schema when adding config fields
   - Provide sensible defaults

3. **Database**
   - Use sqlc for all queries
   - Never write raw SQL in business logic
   - All schema changes through migrations

4. **UI Components**
   - Implement `tea.Model` interface
   - Keep state in model struct
   - Update method should be pure (no side effects)
   - Use theme colors, not hardcoded values

5. **Tools**
   - All parameters must be documented
   - Validate all inputs
   - Return structured errors
   - Handle context cancellation

### Commit Messages

**Format:** Conventional Commits

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(provider): add support for Anthropic Claude 3.7

Add Claude 3.7 Sonnet model with extended context window support.
Includes streaming and caching capabilities.

fix(tui): resolve overlay positioning issue

Fixes #123

docs(readme): update installation instructions

test(tools): add comprehensive tests for grep tool
```

---

## Testing Guidelines

### Current State

**Problem:** Test coverage is low (~4 test files for 41K LOC)

**Priority:** Increase coverage, especially for core modules

### Testing Strategy

1. **Unit Tests**
   - Test individual functions and methods
   - Mock external dependencies (providers, database)
   - Focus on business logic

2. **Integration Tests**
   - Test module interactions
   - Use real SQLite database (in-memory)
   - Test tool execution flow

3. **End-to-End Tests**
   - Test full workflows
   - Currently manual (should be automated)

### Writing Tests

**Location:**
```
internal/llm/tools/ls.go       # Implementation
internal/llm/tools/ls_test.go  # Tests
```

**Example Test:**
```go
func TestLsTool(t *testing.T) {
    // Arrange
    tool := &LsTool{}
    params := map[string]any{
        "path": "/tmp",
    }

    // Act
    result, err := tool.Execute(context.Background(), params)

    // Assert
    assert.NoError(t, err)
    assert.NotNil(t, result)
    assert.True(t, result.Success)
}
```

**Table-Driven Tests:**
```go
func TestLsToolCases(t *testing.T) {
    tests := []struct {
        name        string
        params      map[string]any
        expectError bool
    }{
        {
            name: "valid path",
            params: map[string]any{"path": "/tmp"},
            expectError: false,
        },
        {
            name: "invalid path",
            params: map[string]any{"path": "/nonexistent"},
            expectError: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            tool := &LsTool{}
            result, err := tool.Execute(context.Background(), tt.params)

            if tt.expectError {
                assert.Error(t, err)
            } else {
                assert.NoError(t, err)
                assert.NotNil(t, result)
            }
        })
    }
}
```

### Mocking

**Provider Mocking:**
```go
// TODO: Mock provider not yet implemented
// See: internal/llm/provider/provider.go:158

// When implemented, use for testing:
type MockProvider struct {
    Response *Response
    Err      error
}

func (m *MockProvider) GenerateContent(ctx context.Context, req *Request) (*Response, error) {
    return m.Response, m.Err
}
```

### Testing Tools

**Frameworks:**
- `testing` (standard library)
- `testify/assert` (assertions)
- `testify/require` (fail-fast assertions)

**Coverage:**
```bash
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

---

## Common Tasks

### Task: Add Support for New Model

**Scenario:** Provider X released new model Y

**Steps:**

1. **Add Model Definition**
   ```go
   // internal/llm/models/models.go
   {
       ID:              "provider-x.model-y",
       Name:            "Model Y",
       Provider:        "provider-x",
       MaxTokens:       200000,
       SupportsCaching: true,
       SupportsVision:  false,
   }
   ```

2. **Update Provider Code** (if needed)
   ```go
   // internal/llm/provider/providerx.go
   // Add model-specific logic if required
   ```

3. **Test**
   ```bash
   export PROVIDER_X_API_KEY="..."
   ./opencode
   # Select new model and verify it works
   ```

4. **Update README**
   ```markdown
   ### Provider X

   - Model Y
   ```

### Task: Fix a Bug

**Steps:**

1. **Reproduce**
   - Create minimal reproduction case
   - Document steps in issue/commit

2. **Locate**
   - Use git grep, IDE search
   - Add debug logging if needed

3. **Fix**
   - Make minimal changes
   - Follow existing patterns

4. **Test**
   - Verify fix resolves issue
   - Ensure no regressions
   - Add test to prevent recurrence

5. **Document**
   - Reference issue in commit message
   - Add comments if non-obvious

### Task: Refactor Code

**Guidelines:**

1. **Preserve Behavior**
   - Refactoring should not change functionality
   - Add tests before refactoring if missing

2. **Small Steps**
   - Make incremental changes
   - Commit frequently
   - Each commit should compile and pass tests

3. **Update Documentation**
   - Update godoc comments
   - Update architecture docs if patterns change

### Task: Optimize Performance

**Process:**

1. **Measure**
   ```bash
   go test -bench=. -benchmem
   ```

2. **Profile**
   ```bash
   go test -cpuprofile=cpu.prof
   go tool pprof cpu.prof
   ```

3. **Optimize**
   - Focus on hot paths
   - Don't optimize prematurely

4. **Verify**
   - Re-run benchmarks
   - Ensure correctness maintained

---

## Tool Reference

### Development Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| `go` | Go compiler | https://golang.org/dl/ |
| `sqlc` | SQL code generator | `go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest` |
| `goose` | Database migrations | `go install github.com/pressly/goose/v3/cmd/goose@latest` |
| `goreleaser` | Release automation | `go install github.com/goreleaser/goreleaser@latest` |
| `golangci-lint` | Linter | `go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest` |

### Useful Commands

```bash
# Development
go run main.go                    # Run from source
go build -o opencode             # Build binary
go test ./...                    # Run all tests
go test -v -run TestName         # Run specific test

# Database
sqlc generate                    # Generate SQL code
goose -dir internal/db/migrations sqlite3 .opencode/opencode.db status
goose -dir internal/db/migrations sqlite3 .opencode/opencode.db up

# Code Quality
gofmt -w .                       # Format code
golangci-lint run                # Lint code
go vet ./...                     # Static analysis

# Schema
go run cmd/schema/main.go > opencode-schema.json  # Generate config schema

# Release (maintainers only)
goreleaser release --snapshot --clean  # Test release locally
```

---

## Important Files

### Configuration Files

| File | Purpose |
|------|---------|
| `go.mod` | Go dependencies |
| `sqlc.yaml` | SQL code generation config |
| `.goreleaser.yml` | Release automation config |
| `opencode-schema.json` | JSON schema for user config |
| `.opencode.json` | Example configuration file |

### Core Source Files

| File | Purpose |
|------|---------|
| `main.go` | Application entry point |
| `cmd/root.go` | CLI command setup |
| `internal/app/app.go` | Application service |
| `internal/llm/provider/provider.go` | Provider interface |
| `internal/llm/agent/agent.go` | Agent orchestration |
| `internal/tui/tui.go` | TUI initialization |

### Documentation Files

| File | Purpose |
|------|---------|
| `README.md` | User documentation |
| `CLAUDE.md` | This file - AI assistant guide |
| `UPDATES.md` | Repository status report |
| `LICENSE` | MIT license |

---

## Troubleshooting

### Build Issues

**Problem:** `go build` fails with dependency errors

**Solution:**
```bash
go mod tidy
go mod download
```

**Problem:** sqlc-generated code missing

**Solution:**
```bash
sqlc generate
```

### Runtime Issues

**Problem:** Database errors on startup

**Solution:**
```bash
# Remove corrupted database
rm -rf .opencode/

# Restart - will recreate database
./opencode
```

**Problem:** Provider API errors

**Solution:**
```bash
# Verify API key is set
echo $ANTHROPIC_API_KEY

# Check config file
cat ~/.opencode.json

# Enable debug mode
./opencode -d
```

### Development Issues

**Problem:** Changes not taking effect

**Solution:**
```bash
# Rebuild binary
go build -o opencode

# Or run from source
go run main.go
```

**Problem:** Tests failing

**Solution:**
```bash
# Run with verbose output
go test -v ./...

# Run specific test
go test -v ./internal/llm/tools -run TestLs

# Check for race conditions
go test -race ./...
```

---

## Best Practices for AI Assistants

When helping with OpenCode development:

### Do:
✓ Follow existing code patterns and conventions
✓ Use sqlc for database queries
✓ Add tests for new features
✓ Update documentation (README, godoc)
✓ Use context for cancellation
✓ Handle errors with context
✓ Follow conventional commits
✓ Ask for clarification when uncertain

### Don't:
✗ Write raw SQL in business logic
✗ Modify database schema directly (use migrations)
✗ Hardcode values that should be configurable
✗ Skip error handling
✗ Ignore existing patterns
✗ Make breaking changes without discussion
✗ Add dependencies without justification
✗ Forget to update JSON schema when changing config

### When Adding Features:

1. **Understand the Why**
   - Why is this feature needed?
   - How does it fit the project goals?

2. **Design Before Coding**
   - Which module should it go in?
   - What patterns should it follow?
   - What are the edge cases?

3. **Implement Incrementally**
   - Start with minimal working version
   - Add tests
   - Refine and optimize

4. **Document Thoroughly**
   - User-facing features → README
   - Code → godoc comments
   - Architecture → this file or ADRs

### When Fixing Bugs:

1. **Reproduce First**
   - Understand the bug thoroughly
   - Create a test case

2. **Minimal Fix**
   - Change as little as possible
   - Preserve existing behavior

3. **Prevent Recurrence**
   - Add test that would catch this bug
   - Document if non-obvious

### When Refactoring:

1. **Have a Clear Goal**
   - Improve readability
   - Reduce complexity
   - Improve performance (with measurements)

2. **Preserve Behavior**
   - Tests should still pass
   - Functionality unchanged

3. **Incremental Changes**
   - Small commits
   - Each commit compiles and passes tests

---

## Architecture Decisions

### Why Go?
- Fast compilation and execution
- Great CLI/TUI libraries (Cobra, Bubble Tea)
- Strong standard library
- Good concurrency primitives
- Static binary distribution

### Why SQLite?
- Zero-configuration
- Embedded database
- ACID compliance
- Cross-platform
- No server required

### Why Bubble Tea?
- Modern TUI framework
- Elm architecture (predictable state)
- Great ecosystem (lipgloss, bubbles)
- Active development

### Why Provider Pattern?
- Abstraction enables multi-provider support
- Easy to add new providers
- Consistent interface for business logic
- Runtime provider switching

### Why Tool System?
- Controlled execution for security
- Permission system for user control
- Extensible via MCP
- Clean separation of concerns

---

## Future Considerations

### Planned Improvements

1. **Testing**
   - Increase coverage to 60%+
   - Add integration tests
   - Add E2E test automation

2. **LSP Integration**
   - Expose full protocol to AI
   - Configurable watcher exclusions
   - More language server configs

3. **Documentation**
   - Generate godoc site
   - Architecture decision records
   - Video tutorials

4. **Performance**
   - Profile and optimize hot paths
   - Reduce memory allocations
   - Streaming improvements

5. **Features**
   - Multi-agent workflows
   - RAG integration
   - Web UI
   - Cloud sync

---

## Getting Help

### Resources

- **README.md**: User documentation
- **UPDATES.md**: Current status and roadmap
- **Code**: Read existing implementations
- **Tests**: See `*_test.go` files for examples
- **Issues**: GitHub issues for known problems

### Questions to Ask

1. "Which module should this feature go in?"
2. "What existing pattern should I follow?"
3. "Are there similar implementations I can reference?"
4. "What edge cases should I consider?"
5. "How should this be tested?"

---

## Conclusion

OpenCode is a well-architected project with clear separation of concerns and consistent patterns. By following this guide and existing code conventions, you can effectively contribute to the project while maintaining code quality and consistency.

**Key Takeaways:**

- Use the provider pattern for AI providers
- Use the tool pattern for AI actions
- Always use sqlc for database queries
- Always use migrations for schema changes
- Follow conventional commits
- Add tests for new features
- Update documentation

**Remember:** When in doubt, look at existing code for patterns and ask questions before making major changes.

---

**Document Maintenance:**

This document should be updated when:
- Major architectural changes occur
- New patterns are introduced
- Common issues are identified
- Development workflows change

**Last Updated:** 2025-11-17
**Next Review:** After major version release
