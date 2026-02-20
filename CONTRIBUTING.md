# Contributing to IC-AGI

Thanks for your interest in contributing. IC-AGI is a security-critical framework, so we hold contributions to a higher standard than a typical open source project. This document explains what we expect.

## Code of conduct

Be respectful, be direct, be honest. If you think something is wrong with the project, say so. We'd rather hear hard truths than polite silence.

## Getting started

1. Fork the repo and create a feature branch
2. Make your changes with tests
3. Run the full test suite: `pytest` (Python) or `npm test` (TypeScript)
4. Open a PR against `main`

## What we look for in PRs

### Tests are mandatory

Every PR must include tests that cover the new or changed behavior. For security modules, tests should map to specific TLA+ properties where applicable. Add a comment block at the top of each test file:

```typescript
// Covers TLA+ properties:
// P1 (no unilateral auth) - threshold enforcement
// P2 (K >= 2 constructor precondition)
// P3 (denial finality)
```

### Security-sensitive code gets extra scrutiny

Anything touching cryptographic primitives, authorization logic, token verification, or sandbox enforcement will get a thorough line-by-line review. This is not personal. It's the nature of the project.

Pay special attention to:
- HMAC verification must use constant-time comparison (`hmac.compare_digest` in Python, `timingSafeEqual` in Node)
- Threshold checks must be exact (`>=` not `>`)
- Token budget decrements must be atomic with validation
- Hash chain operations must use canonical serialization

## AI-generated code policy

We welcome AI-assisted contributions. Most of us use AI tools daily and it would be hypocritical to pretend otherwise.

However, IC-AGI implements cryptographic authorization primitives. Code that protects systems from intelligent adversaries needs to be reviewed by humans who understand what it does and why.

### Requirements for AI-assisted PRs

1. **Disclose it.** State in the PR description which tool was used (e.g. Claude Code, GitHub Copilot, Cursor, etc.). No judgment, just transparency.

2. **Attest to human review.** Add a line like:
   > Generated with [tool]. Reviewed by [your name] with focus on [areas].
   
   "Areas" should include the security-critical paths: crypto operations, authorization logic, token lifecycle, sandbox enforcement.

3. **Understand what you're submitting.** If the reviewer asks "why does this line use timingSafeEqual instead of `===`?" you should be able to answer from understanding, not by re-prompting the AI. You are the author of record. You are responsible for the code.

### Why this matters

IC-AGI is a framework for controlling AI agents. If we can't maintain rigor about AI-generated contributions to the framework itself, we undermine the thesis of the project. The standard we walk past is the standard we accept.

This isn't about gatekeeping. It's about making sure every line of security code has a human who understands it and stands behind it.

## Cross-language contributions

IC-AGI has implementations in Python (upstream) and TypeScript. When contributing to a non-Python implementation:

- **TLA+ property preservation is mandatory.** The formal model is the source of truth. Your implementation must satisfy the same properties (P1-P9 and any future additions).
- **Hash compatibility matters.** Use snake_case keys in hash payloads to maintain cross-language hash verification. Add a code comment explaining why, so future contributors don't "fix" it to camelCase.
- **Constructor ergonomics can differ.** Parameter order and naming can adapt to language conventions, but document any differences from the Python API in the README.
- **License must be Apache 2.0.** All contributions to IC-AGI ship under Apache 2.0, matching the upstream license.

## Reporting security issues

If you find a security vulnerability, **do not open a public issue.** Email security@ic-agi.dev (or open a GitHub Security Advisory) with:

- Description of the vulnerability
- Steps to reproduce
- Your assessment of severity

We'll respond within 48 hours.

## Questions?

Open an issue or start a discussion. We'd rather answer a question upfront than review a PR that went in the wrong direction.
