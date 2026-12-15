# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Test Commands

```bash
# Development loop (recommended): kills old instance, builds, tests, packages, relaunches
./Scripts/compile_and_run.sh

# Quick build
swift build                    # debug
swift build -c release         # release

# Run tests
swift test                     # full suite
swift test --filter <TestName> # single test class

# Live integration tests (require CLI login)
LIVE_TEST=1 swift test --filter LiveAccountTests
LIVE_CLAUDE_FETCH=1 swift test --filter liveClaudeFetchPTY
LIVE_CODEX_STATUS=1 swift test --filter liveCodexStatus

# Lint and format (must pass before handoff)
pnpm check                     # combined format + lint check
swiftformat Sources Tests      # auto-format
swiftlint --strict             # lint

# Package the app bundle
./Scripts/package_app.sh       # creates CodexBar.app

# Sign and notarize for release
./Scripts/sign-and-notarize.sh # requires APP_STORE_CONNECT_* env vars
```

## Architecture

CodexBar is a Swift 6 macOS 15+ menu bar app that displays usage limits for Codex and Claude Code CLIs.

### Target Structure (Package.swift)

- **CodexBarCore**: Shared library for data fetching/parsing (CLI probes, PTY runner, web scraping, usage models)
- **CodexBar**: Main menu bar app (SwiftUI/AppKit hybrid, Sparkle updates)
- **CodexBarCLI**: Command-line interface using Commander
- **CodexBarWidget**: WidgetKit extension for desktop widgets
- **CodexBarClaudeWatchdog**: Standalone watchdog utility

### Key Source Files

**Data Fetching (Sources/CodexBarCore)**:
- `ClaudeStatusProbe.swift`, `CodexStatusProbe.swift`, `GeminiStatusProbe.swift`: Provider-specific PTY probes
- `TTYCommandRunner.swift`: Pseudo-TTY driver for CLI interaction
- `OpenAIWeb/`: Browser cookie import and dashboard scraping (Safari, Chrome, Firefox)
- `UsageFetcher.swift`: Unified usage data retrieval

**App Layer (Sources/CodexBar)**:
- `StatusItemController.swift`: NSStatusItem management, menu building, icon rendering
- `UsageStore.swift`: State management and background refresh loop
- `SettingsStore.swift`: UserDefaults-backed preferences
- `IconRenderer.swift`: Dynamic menu bar icon with usage bars
- `MenuCardView.swift`, `MenuContent.swift`: SwiftUI menu UI

### Data Flow

1. `UsageStore` triggers refresh on cadence (1m/2m/5m/15m)
2. Status probes run CLI commands in PTY (`/usage`, `/status`)
3. Parsed results update `UsageStore` state
4. `StatusItemController` rebuilds menu and renders icon
5. Optional: OpenAI web scraping for additional dashboard data

## Code Style

- **SwiftFormat/SwiftLint**: Run `pnpm check` before handoff
- **Indentation**: 4 spaces, 120-char line limit
- **Explicit self**: Intentional—do not remove
- **Observation**: Use `@Observable` models with `@State`/`@Bindable`; avoid legacy `ObservableObject`
- **Provider isolation**: Never mix identity fields between providers (Codex vs Claude)

## Testing

- Test files: `Tests/CodexBarTests/*Tests.swift`
- Naming: `FeatureNameTests` class with `test_caseDescription` methods
- Add fixtures for new parsing scenarios
- TTY tests: `TTYIntegrationTests.swift` for PTY driver behavior

## After Code Changes

Always rebuild and restart the app to validate:
```bash
./Scripts/compile_and_run.sh
```
