# Effective Go

A Claude skill for applying **idiomatic Go best practices** when reviewing, writing, or refactoring Go code.

## Overview

This skill distills common Go review comments and best practices from the official [Effective Go](https://golang.org/doc/effective_go.html), [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments), and community resources. It provides a structured checklist and concrete fixes for violations across:

- Formatting & tooling
- Naming conventions
- Comments & documentation
- Error handling
- Interfaces & abstractions
- Concurrency & context usage
- Functions & methods
- Memory & data structures
- HTTP client/server production patterns
- Testing & examples
- Project architecture

## When to Use

Mention the skill or ask Claude questions about Go code in any of these scenarios:

- **Reviewing Go code** — Get a structured checklist and fixes for style violations
- **Writing new Go code** — Learn idiomatic patterns while coding
- **Refactoring existing code** — Identify violations and see before/after improvements
- **Go-specific questions** — Ask about receiver types, error handling, goroutine safety, context usage, timeouts, or any Go idiom

The skill activates automatically on mentions of:
- Gofmt, goimports, go vet
- Effective Go or Go Code Review Comments
- Goroutine leaks, context.Context usage
- Receiver types or Go-specific idioms
- Any `.go` file review or Go code snippet

## How It Works

1. **Review Checklist** — Walk through categories (formatting, naming, errors, concurrency, etc.)
2. **Findings** — Violations are flagged with the rule name, offending line, and concrete fixes
3. **Best Practices** — Patterns explained with rationale and examples
4. **Refactoring** — Before/after versions when refactoring code

## Documentation

- **[SKILL.md](SKILL.md)** — Full skill definition with detailed checklist and rules
- **[references/best-practices.md](references/best-practices.md)** — Extended rationale and examples for every rule

## Quick Example

**Bad:**
```go
func NewThinger() Thinger { ... }
err := DoSomething()
client := &http.Client{}
```

**Good:**
```go
func NewThinger() *Thinger { ... }  // Return concrete type
if err != nil { return err }        // Check error first
client := &http.Client{Timeout: 30 * time.Second}  // Always set timeout
```

## Getting Started

1. Ask Claude to review your Go code
2. Reference "effective Go" or "best practices" for automatic style checks
3. Check [SKILL.md](SKILL.md) for the full checklist
4. Read [references/best-practices.md](references/best-practices.md) for detailed explanations