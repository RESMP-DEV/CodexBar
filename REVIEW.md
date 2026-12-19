<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/CodexBar

## What matters

- RESMP-DEV/CodexBar is the source of truth for showing OpenAI Codex and Claude Code usage without having to log in.
- `Sources/CodexBar` is a Swift 6 menu bar app; keep changes small, reuse existing helpers, and mirror new logic with focused tests under `Tests/CodexBarTests`.
- Provider data stays siloed: usage and account info for Claude and Codex never display identity or plan fields sourced from a different provider.
- Prefer modern SwiftUI and Observation macros: `@Observable` models with `@State` ownership and `@Bindable` in views, avoiding `ObservableObject`, `@ObservedObject`, and `@StateObject`.
- SwiftPM is the package manager; avoid adding dependencies or tooling without confirmation.
- 4-space indent, 120-char lines, and explicit `self` are intentional.

## Blocking

- A change that renders a provider identity or plan field sourced from a different provider in `Sources/CodexBar`.
- A change that introduces `ObservableObject`, `@ObservedObject`, or `@StateObject` instead of `@Observable`, `@State`, and `@Bindable`.
- A change that adds a dependency to `Package.swift` without confirmation named in the PR body.
- A change that edits root-level zips or `appcast.xml` outside a release, or changes `Sources/` without a matching test under `Tests/CodexBarTests`.
- A change that removes explicit `self` or reformats `Sources/` and `Tests/` away from `swiftformat` and `swiftlint --strict` style.

## Accepted

- Do not flag explicit `self`; `AGENTS.md` records it as intentional.
- Do not flag root-level zips and `appcast.xml` churn during a release; `AGENTS.md` names them generated artifacts owned by releases.
- Do not flag the `Scripts/` commands that kill and relaunch `CodexBar.app`; `AGENTS.md` requires them so behavior is validated against the freshly built bundle.

## Severity calibration

- **critical:** Credential exposure or private data leaking, such as `~/.codex/auth.json` contents or imported browser cookies reaching logs or the UI.
- **high:** Provider data is mixed across providers, or the usage display is materially wrong.
- **medium:** A missing focused XCTest for new parsing or formatting logic, or a missing `CHANGELOG.md` entry.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `swift test` passes on the change, or `./Scripts/compile_and_run.sh` builds, tests, packages, relaunches, and confirms `CodexBar.app` stays running.
- `pnpm check` passes after any code change, with every reported format or lint issue fixed before handoff.
- `swiftformat Sources Tests` and `swiftlint --strict` pass, and UI changes attach screenshots or GIFs to the PR.
