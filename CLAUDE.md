# CLAUDE.md

## Project Overview

A Lisp interpreter implemented in Go. It is a LISP-1 (single namespace) with static scoping, arbitrary-precision arithmetic via `math/big.Rat`, and a REPL-based interface. The implementation follows the paper "A MICRO-MANUAL FOR LISP - NOT THE WHOLE TRUTH".

**Module:** `github.com/jonbodner/my_lisp`
**Go version:** 1.19+
**External dependencies:** None (standard library only)
**License:** MIT

## Quick Reference

```bash
# Build
go build .

# Run all tests
go test ./...

# Run tests with verbose output
go test ./... -v

# Format code
go fmt ./...

# Static analysis (optional, not CI-enforced)
go vet ./...
staticcheck ./...
golangci-lint run

# Run the REPL
go run .
```

## Architecture

The interpreter uses a classic layered pipeline:

```
Input → Scanner → Parser → Evaluator → Output
         (tokens)  (AST)    (result)
```

### Package Structure

| Package | Purpose | Key files |
|---------|---------|-----------|
| `main` | REPL entry point; reads stdin, drives the pipeline | `main.go` |
| `scanner/` | Lexical analysis — tokenizes input strings, tracks paren depth | `scanner.go` |
| `parser/` | Recursive descent parser — converts tokens to `Expr` AST | `parser.go`, `parseError.go` |
| `evaluator/` | Core evaluation engine — special forms, function application, env management | `evaluator.go`, `math.go` |
| `types/` | All data types — `Expr`, `SExpr`, `Atom`, `Nil`, `Lambda`, `Env`, `Token` | `types.go` |
| `global/` | Global debug flag and conditional logging | `global.go` |
| `assert/` | Custom test assertion helpers (`True`, `Equals`, `NotNil`, `Nil`) | `assert.go` |

### Data Flow

1. **Scanner** (`scanner.Scan`) tokenizes a line of input into `[]types.Token` and returns parenthesis depth for multi-line input support.
2. **Parser** (`parser.Parse`) converts the token list into an `Expr` tree (S-expressions, atoms, nil).
3. **Evaluator** (`evaluator.Eval`) recursively evaluates the `Expr` tree against an environment, producing a result `Expr`.

### Key Types

- `Expr` — interface representing any expression (implemented by `*SExpr`, `Atom`, `Nil`, `Lambda`)
- `SExpr` — cons cell with `Left` and `Right` fields
- `Atom` — string-based symbol type
- `Nil` — singleton nil value (`types.NIL`)
- `Lambda` — closure capturing `ParentEnv`, `Params`, and `Body`
- `Env` — interface for variable lookup/storage (`GlobalEnv`, `LocalEnv`)
- `Token` — interface for lexer tokens (`LParen`, `RParen`, `Dot`, `Quote`, `NAME`)

### Implemented Special Forms

`QUOTE`, `CAR`, `CDR`, `CONS`, `ATOM`, `EQ`, `COND`, `LABEL`, `SETQ`, `LAMBDA`, `PROGN`, `LET`, `DELETE`, `STORE`, `LOAD`, `**DEBUG**`

### Arithmetic

`+`, `-`, `*`, `/` — implemented in `evaluator/math.go` using `math/big.Rat` for infinite-precision rational arithmetic. Operators accept variable argument counts.

## Code Conventions

### Naming

- **Packages:** lowercase (`scanner`, `parser`, `evaluator`, `types`)
- **Exported types:** PascalCase (`SExpr`, `Lambda`, `LocalEnv`, `ParseError`)
- **Unexported functions:** camelCase (`evalInner`, `processLambda`)
- **Lisp constants/special forms:** UPPERCASE (`T`, `NIL`, `LPAREN`, `QUOTE`)
- **Token singletons:** package-level `var` in UPPERCASE (`types.LPAREN`, `types.NIL`)

### Style

- Standard `go fmt` formatting
- Interface-based polymorphism (`Expr`, `Env`, `Token`)
- Error handling with custom types (`parser.ParseError` includes position context)
- Dispatch map pattern for special form evaluation
- Debug logging via `global.Log()` (writes to stderr, controlled by `global.Debug` flag)

### Testing

- Uses Go's built-in `testing` package
- Custom assertion helpers in `assert/` package (wrap `*testing.T`)
- Table-driven tests preferred
- Tests cover scanner, parser, evaluator, and type formatting
- No external test dependencies

## Important Notes

- There is no CI/CD pipeline configured — tests and linting must be run manually.
- There is no `Makefile` — use `go` commands directly.
- The `.gitignore` excludes JetBrains IDE files (`.idea`, `*.iml`).
- The `global.Debug` flag defaults to `true`, producing verbose logging to stderr.
- `STORE` and `LOAD` special forms serialize/deserialize the global environment to/from disk files.
- `LocalEnv.Put` propagates assignments to parent scopes if the variable already exists there (no shadowing on reassignment).
