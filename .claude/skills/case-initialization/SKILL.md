---
name: case-initialization
description: Project initialization skill for setting up new repositories with standardized structure, tooling, and Claude Code integration. Use when the user wants to initialize a new project (開案建制初始化) with proper directory structure, configuration files, development toolchain, and CI/CD templates.
---

# Case Initialization Skill (開案建制初始化)

Initialize new projects with a standardized structure, development toolchain, and Claude Code integration. This skill scaffolds the entire project from an empty (or near-empty) repository into a production-ready development environment.

## Supported Project Types

| Type | Dependency Manifest | Package Manager |
|------|-------------------|-----------------|
| Node.js (TypeScript) | `package.json` | npm / yarn / pnpm |
| Python | `pyproject.toml` / `requirements.txt` | pip / poetry / uv |
| Go | `go.mod` | go modules |
| Rust | `Cargo.toml` | cargo |
| Monorepo | Multiple manifests | Varies per workspace |

## Workflow

Make a todo list for all the tasks in this workflow and work on them one after another.

### 1. Detect or Confirm Project Type

Analyze the repository to determine the project context:

- If dependency manifests already exist, infer the project type automatically
- If the repository is empty, **ask the user** what type of project they want to create
- Confirm the project name (default: repository directory name)
- Confirm the target language version or runtime (e.g., Node 20, Python 3.12, Go 1.22)

**Key questions to resolve:**
- What is the project type? (web app, API service, CLI tool, library, monorepo)
- What is the primary language/framework?
- Does the user have specific preferences for tooling (linter, formatter, test framework)?

### 2. Create Directory Structure

Generate the standard directory scaffold based on project type.

**Node.js / TypeScript:**
```
src/
  index.ts
tests/
  example.test.ts
.github/
  workflows/
docs/
```

**Python:**
```
src/<project_name>/
  __init__.py
  main.py
tests/
  __init__.py
  test_example.py
.github/
  workflows/
docs/
```

**Go:**
```
cmd/<project_name>/
  main.go
internal/
pkg/
tests/
.github/
  workflows/
docs/
```

**Rust:**
```
src/
  main.rs (binary) or lib.rs (library)
tests/
.github/
  workflows/
docs/
```

**Key principles:**
- Only create directories that are immediately useful — avoid empty placeholder folders
- Include a minimal working entry point (e.g., `src/index.ts` with a hello world)
- Include at least one example test file that passes

### 3. Generate Configuration Files

Create project-level configuration files:

#### 3a. Git Configuration
- `.gitignore` — language-specific ignore patterns (node_modules, __pycache__, target/, etc.)

#### 3b. Dependency Manifest
- Initialize the dependency manifest with project metadata
- `package.json` / `pyproject.toml` / `go.mod` / `Cargo.toml`
- Include baseline dev dependencies for linting, formatting, and testing

#### 3c. Linter & Formatter
Based on project type, set up the standard toolchain:

| Type | Linter | Formatter |
|------|--------|-----------|
| Node.js/TS | ESLint | Prettier |
| Python | Ruff | Ruff |
| Go | golangci-lint | gofmt (built-in) |
| Rust | clippy | rustfmt |

Create the corresponding config files (`.eslintrc`, `ruff.toml`, `.golangci.yml`, etc.)

#### 3d. TypeScript Configuration (if applicable)
- `tsconfig.json` with strict mode enabled

### 4. Set Up Testing Framework

Configure a testing framework appropriate for the project:

| Type | Framework |
|------|-----------|
| Node.js/TS | Vitest or Jest |
| Python | pytest |
| Go | built-in `testing` |
| Rust | built-in `#[test]` |

- Add test runner scripts to the manifest (e.g., `"test": "vitest"` in package.json)
- Ensure the example test passes when run

### 5. Create CI/CD Template

Generate a GitHub Actions workflow at `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Language-specific setup steps
      # Install dependencies
      # Run linter
      # Run tests
```

Adapt the workflow steps based on the detected project type.

### 6. Set Up Claude Code Integration

Create Claude Code project-level configuration:

#### 6a. Project Settings

Create or update `.claude/settings.json`:
```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/session-start.sh"
          }
        ]
      }
    ]
  }
}
```

#### 6b. Session Start Hook

Create `.claude/hooks/session-start.sh` to auto-install dependencies:

```bash
#!/bin/bash
set -euo pipefail

if [ "${CLAUDE_CODE_REMOTE:-}" != "true" ]; then
  exit 0
fi

# Install dependencies based on project type
# (npm install / pip install / go mod download / cargo build)
```

#### 6c. CLAUDE.md Project Instructions

Create a `CLAUDE.md` at the project root with:
- Project overview and purpose
- Key commands (build, test, lint)
- Architecture notes
- Coding conventions

### 7. Install Dependencies

Run the appropriate install command:
- `npm install` for Node.js
- `pip install -e ".[dev]"` or `poetry install` for Python
- `go mod tidy` for Go
- `cargo build` for Rust

### 8. Validate Setup

Run validation checks to ensure everything works:

1. **Linter** — Run the linter on the example source file
2. **Tests** — Run the test suite and verify the example test passes
3. **Build** (if applicable) — Run a build to confirm compilation works

If any step fails, fix the issue and re-validate.

### 9. Commit and Push

Create an initial commit with all generated files and push to the remote branch.

Commit message format:
```
chore: initialize project with <type> scaffold

- Set up directory structure
- Configure <linter> + <formatter>
- Add <test-framework> with example test
- Create CI/CD workflow
- Integrate Claude Code hooks
```

## Wrap Up

Provide a summary to the user:

* Project type and structure created
* Toolchain configured
  - Linter: ✅/‼️ (name + status)
  - Formatter: ✅/‼️ (name + status)
  - Test framework: ✅/‼️ (name + status)
* CI/CD: ✅/‼️ GitHub Actions workflow
* Claude Code integration
  - SessionStart hook: ✅/‼️
  - CLAUDE.md: ✅/‼️
* Validation results
  1. ✅/‼️ Linter execution
  2. ✅/‼️ Test execution
  3. ✅/‼️ Build (if applicable)
* Next steps for the user
