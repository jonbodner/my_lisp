# Codebase Findings: Bugs and Modernization Opportunities

Analysis performed February 2025 against Go 1.22+ idioms.

---

## Bugs

### 1. Broken format verb in `car` and `cdr` error paths

**Files:** `evaluator/evaluator.go:231`, `evaluator/evaluator.go:259`

The format string `%types.T` is not a valid Go format verb. It should be `%T`. The current code would produce garbled output like `unknown types.Expr type found: %!t(missing)ypes.T` instead of the actual type name.

```go
// Current (broken)
return nil, fmt.Errorf("unknown types.Expr type found: %types.T", a2)

// Correct
return nil, fmt.Errorf("unknown Expr type found: %T", a2)
```

### 2. Wrong operator name in `times` error message

**File:** `evaluator/math.go:110`

The `times` function reports `"-"` in its error message instead of `"*"`:

```go
// Current (wrong)
return nil, errors.New("- requires at least one parameter")

// Correct
return nil, errors.New("* requires at least one parameter")
```

### 3. Division by zero panic

**File:** `evaluator/math.go:165`

`div` calls `r2.Inv(r2)` without checking if `r2` is zero. Passing a zero-valued `*big.Rat` to `Inv` will panic at runtime.

### 4. `EMPTY` used as false value instead of `NIL`

**Files:** `evaluator/evaluator.go:328,367,387,398`

In standard Lisp, the false value is NIL. This codebase returns `types.EMPTY` (`&SExpr{Left: NIL, Right: NIL}`) as the false/nil result from `atom`, `equal`, and `cond`. This means `(EQ 1 2)` prints `()` rather than `NIL`, and a consumer checking `result == types.NIL` after an equality test would get the wrong answer.

### 5. EOF drops unparsed tokens in the REPL and `internalRepl`

**Files:** `main.go:28-30`, `evaluator/evaluator.go:562-566`

When EOF is encountered, the code sets `done = true` and `continue`s, skipping any accumulated tokens that haven't yet been parsed. If the last line of input doesn't end with a newline, the final expression is silently lost.

```go
// Current
if err != io.EOF {
    log.Fatal(err)
}
done = true
continue  // <-- skips processing of accumulated tokens
```

### 6. `SExpr.String()` infinite loop on non-Atom, non-SExpr right values

**File:** `types/types.go:32-42`

The `for` loop in `SExpr.String()` only handles `Atom` and `*SExpr` in the type switch. If `cur` is a `Lambda` (or any other `Expr` implementor), the switch falls through without updating `cur` or breaking, causing an infinite loop.

```go
for cur := s.Right; cur != NIL; {
    out += " "
    switch c := cur.(type) {
    case Atom:
        // handled
    case *SExpr:
        // handled
    // Missing: Lambda, and any future Expr types
    }
}
```

### 7. `internalRepl` environment is isolated from `TopLevel`

**File:** `evaluator/evaluator.go:551-594`

`LOAD` creates a fresh `GlobalEnv` and evaluates the file's expressions in it. If the loaded file references symbols that exist in `TopLevel`, lookup will fail because `GlobalEnv` doesn't chain to a parent. Only the result is merged back into `TopLevel` afterward.

### 8. Package-level mutable `depth` variable is not goroutine-safe

**File:** `evaluator/evaluator.go:115`

`var depth = 0` is incremented/decremented by `evalInner` without synchronization. While the current code is single-threaded, this would cause data races if `Eval` is ever called concurrently.

---

## Modernization: Go Idiom Updates

### 1. Upgrade `go.mod` to a current Go version

**File:** `go.mod`

The module declares `go 1.19` (released August 2022). Upgrading to `go 1.22` or `go 1.23` unlocks:
- Range-over-integer (`for i := range n`)
- Loop variable capture fix (no more accidental closure bugs)
- `log/slog` structured logging
- `slices` and `maps` standard library packages
- Better toolchain management

### 2. Replace `interface{}` with `any`

**Files:** `global/global.go:9`, `assert/assert.go:20,26,32`

The `any` alias for `interface{}` has been available since Go 1.18 and is the preferred form in modern Go.

```go
// Before
func Log(vals ...interface{})
func (a Assert) Equals(msg string, val1, val2 interface{})

// After
func Log(vals ...any)
func (a Assert) Equals(msg string, val1, val2 any)
```

### 3. Use `fmt.Errorf` with `%w` for error wrapping

**Files:** Throughout `evaluator/evaluator.go`, `evaluator/math.go`

Many errors discard context. Where an inner error is available, wrap it:

```go
// Before
return nil, fmt.Errorf("%s is not a valid number", ev)

// After (when wrapping an existing error)
return nil, fmt.Errorf("evaluating %s: %w", ev, err)
```

### 4. Group imports consistently

**File:** `evaluator/math.go`

Standard Go convention separates stdlib imports from local imports with a blank line. `math.go` mixes them together:

```go
// Before
import (
    "errors"
    "fmt"
    "github.com/jonbodner/my_lisp/global"
    "github.com/jonbodner/my_lisp/types"
    "math/big"
)

// After
import (
    "errors"
    "fmt"
    "math/big"

    "github.com/jonbodner/my_lisp/global"
    "github.com/jonbodner/my_lisp/types"
)
```

### 5. Remove dead code

**Files:**
- `types/types.go:49-76` — Large commented-out alternative `String()` implementation
- `main.go:41,43-45` — Commented-out debug lines
- `parser/parser.go:10,47,67,71` — Commented-out `fmt.Println` debug lines
- `evaluator/evaluator.go:576-579` — Commented-out debug lines
- `evaluator/evaluator.go:883-899` — Stale TODO block at bottom of file

### 6. Remove or implement empty test stubs

**File:** `evaluator/evaluator_test.go:90-132`

There are 9 empty test functions (`TestQuote`, `TestCar`, `TestCdr`, `TestCons`, `TestEq`, `TestAtom`, `TestCond`, `TestEnv`, `TestLambda`, `TestLabel`, `TestSetq`). These give false confidence in test coverage. Either implement them or delete them.

### 7. Replace `reflect`-based type checks in scanner tests

**File:** `scanner/scanner_test.go`

The test helper uses `reflect.TypeOf` to check token types, which is verbose and fragile. Idiomatic Go uses type switches or type assertions:

```go
// Before
reflect.TypeOf(tokens[pos]) != tokenType

// After — just check values directly
if tokens[0] != types.LPAREN { ... }
```

### 8. Use `t.Errorf`/`t.Fatalf` with messages instead of bare `t.Fail()`

**File:** `types/types_test.go`

Bare `t.Fail()` calls provide zero diagnostic information when a test fails. Use `t.Errorf` with context:

```go
// Before
if emptyList.String() != "()" {
    t.Fail()
}

// After
if got := emptyList.String(); got != "()" {
    t.Errorf("emptyList.String() = %q, want %q", got, "()")
}
```

### 9. Replace `fmt.Println` in tests with `t.Log`

**Files:** `parser/parser_test.go:71,79,85,89,96`, `scanner/scanner_test.go:65`, `types/types_test.go:10,16,22,28,34,40`

`fmt.Println` in tests always prints, cluttering output. `t.Log` only prints when `-v` is passed or the test fails.

### 10. Call `t.Helper()` in the custom assert package

**File:** `assert/assert.go`

The custom assertion methods should call `t.Helper()` (available since Go 1.9) so that test failure output points to the caller's line, not the assert package's line:

```go
func (a Assert) True(msg string, test bool) {
    a.T.Helper()
    if !test {
        a.T.Fatalf("True Test failed: %s", msg)
    }
}
```

This would also let the manual `getTestLineString()` / `runtime.Caller` logic be removed entirely.

### 11. Clean up error messages with `types.` prefix leaking into user-facing strings

**Files:** `evaluator/evaluator.go:196,423,458` and others

Error messages like `"shouldn't have an types.Atom after a QUOTE"` and `"LABEL can only be assigned to an types.Atom"` expose Go package paths to the user. These should read `"...an Atom..."`.

### 12. Consolidate `init()` functions

**Files:** `evaluator/evaluator.go:87-109`, `evaluator/math.go:11-16`

The `BuiltIn` map is populated across two `init()` functions in separate files, making it hard to see the full set of built-in operations. Consider a single initialization point (either one `init` or an explicit `NewEvaluator` constructor).

### 13. Replace `make([]rune, 0)` with `nil`

**File:** `scanner/scanner.go:16`

`make([]rune, 0)` allocates unnecessarily. Setting the slice to `nil` has the same behavior for `append` and `len` checks:

```go
// Before
curTokenTxt = make([]rune, 0)

// After
curTokenTxt = nil
```

### 14. Use pointer receivers consistently on `LocalEnv`

**File:** `types/types.go:136,151,166`

`LocalEnv` methods use value receivers but mutate the internal map. While this works because maps are reference types, it's misleading. Pointer receivers make the intent to mutate explicit and prevent accidental copies.

### 15. Consider replacing the `global.Debug` flag with `log/slog`

**File:** `global/global.go`

The `global` package is a thin wrapper around a boolean flag and `log.Println`. Go 1.21+ provides `log/slog` for structured, leveled logging which would replace this pattern entirely and support more granular control.
