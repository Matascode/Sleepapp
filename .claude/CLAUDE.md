# Sleepapp Project

A sleep tracking / wellness app for iOS/macOS built with Swift.

## Tech Stack

- Swift / SwiftUI
- iOS / macOS
- Swift Concurrency (actors, async/await)
- Swift Testing / XCTest

## Critical Rules

### Code Organization

- Many small files over few large files
- High cohesion, low coupling
- 200-400 lines typical, 800 max per file
- Organize by feature/domain

### Code Style

- No emojis in code or comments
- Immutability: prefer `let` over `var`
- No `print()` in production code — use `Logger`
- Proper error handling with `do/try/catch`
- Use `@Observable` for state management

### Testing

- TDD: Write tests first
- 80% minimum coverage
- Use Swift Testing framework (`@Test`, `#expect`)
- Unit test all business logic
- UI tests for critical flows

### Security

- No hardcoded secrets or API keys
- Use Keychain for sensitive data
- Validate all inputs
- Use structured concurrency — no data races

## Swift Patterns

- Use actors for shared mutable state (`swift-actor-persistence` skill)
- Protocol-based DI for testability (`swift-protocol-di-testing` skill)
- SwiftUI with `@Observable` macro
- Swift 6.2 concurrency (`swift-concurrency-6-2` skill)

## Available Commands

- `/tdd` - Test-driven development workflow
- `/plan` - Create implementation plan
- `/code-review` - Review code quality
- `/build-fix` - Fix build errors
- `/security-review` - Security audit

## Git Workflow

- Conventional commits: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`
- Never commit to main directly
- All tests must pass before merge
