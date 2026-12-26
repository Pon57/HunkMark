# Changelog

All notable changes to this project are documented in this file.

## [v4.1.1](https://github.com/Pon57/HunkMark/compare/v4.1.0...v4.1.1) - 2026-12-26

### Dependency Updates
- chore(deps): update actions/setup-node action to v7.2.0 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/103
- chore(deps): update songmu/tagpr action to v1.22.1 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/106

## [v4.1.0](https://github.com/Pon57/HunkMark/compare/v4.0.4...v4.1.0) - 2026-11-26

### General Changes
- Restore line-level Viewed in GitHub pull request diffs by @Pon57 in https://github.com/Pon57/HunkMark/pull/101
- Align Viewed with GitHub’s line dropdown by @Pon57 in https://github.com/Pon57/HunkMark/pull/102
### Dependency Updates
- chore(deps): update dependency jsdom to v30.1.3 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/91
- chore(deps): update songmu/tagpr action to v1.21.3 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/93
- chore(deps): update actions/create-github-app-token action to v3.3.0 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/89
- chore(deps): update actions/setup-node action to v7.1.0 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/88
- chore(deps): update dependency ubuntu to v26 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/90
- chore(deps): update songmu/tagpr action to v1.21.4 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/96
- chore(deps): update dependency node to v26 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/95
- build(deps-dev): bump undici from 8.12.1 to 8.12.3 by @dependabot[bot] in https://github.com/Pon57/HunkMark/pull/94
- chore(deps): update actions/create-github-app-token action to v3.4.0 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/100
- chore(deps): update songmu/tagpr action to v1.22.0 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/98
- chore(deps): update node.js to v26 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/97
- chore(deps): update dependency jsdom to v31 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/99

## [v4.0.4](https://github.com/Pon57/HunkMark/compare/v4.0.3...v4.0.4) - 2026-10-14

### Bug Fixes
- fix: keep review runtime inactive outside PR diffs by @Pon57 in https://github.com/Pon57/HunkMark/pull/85
- fix: scope reconnect notices to PR diff routes by @Pon57 in https://github.com/Pon57/HunkMark/pull/86
### Dependency Updates
- chore(deps): update songmu/tagpr action to v1.21.2 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/83

## [v4.0.3](https://github.com/Pon57/HunkMark/compare/v4.0.2...v4.0.3) - 2026-10-13

### Bug Fixes
- fix: keep Viewed spacing aligned with comment controls by @Pon57 in https://github.com/Pon57/HunkMark/pull/81
- fix: keep Viewed labels out of copied diff text by @Pon57 in https://github.com/Pon57/HunkMark/pull/82
### Dependency Updates
- chore(deps): update dependency jsdom to v30.1.2 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/79

## [v4.0.2](https://github.com/Pon57/HunkMark/compare/v4.0.1...v4.0.2) - 2026-10-09

### Bug Fixes
- fix: prevent file tooltip scroll overflow by @Pon57 in https://github.com/Pon57/HunkMark/pull/76
- fix: keep panel clearance inside the diff layout by @Pon57 in https://github.com/Pon57/HunkMark/pull/77
- perf: keep sticky hunk headers responsive while scrolling by @Pon57 in https://github.com/Pon57/HunkMark/pull/75

## [v4.0.1](https://github.com/Pon57/HunkMark/compare/v4.0.0...v4.0.1) - 2026-10-07

### Bug Fixes
- fix: keep Viewed diff reveals responsive by @Pon57 in https://github.com/Pon57/HunkMark/pull/73

## [v4.0.0](https://github.com/Pon57/HunkMark/compare/v3.2.2...v4.0.0) - 2026-10-06

### Breaking Changes
- feat!: preserve compact sticky hunk returns and require Chrome 152+ by @Pon57 in https://github.com/Pon57/HunkMark/pull/69
### Bug Fixes
- fix: reuse cached Viewed restores for renamed files by @Pon57 in https://github.com/Pon57/HunkMark/pull/67
- fix: prevent viewport jumps when collapsing sticky hunks by @Pon57 in https://github.com/Pon57/HunkMark/pull/72
### Dependency Updates
- chore(deps): update songmu/tagpr action to v1.21.1 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/70
- bump source-map-js from 1.2.1 to 1.2.2 by @dependabot[bot] in https://github.com/Pon57/HunkMark/pull/71

## [v3.2.2](https://github.com/Pon57/HunkMark/compare/v3.2.1...v3.2.2) - 2026-10-02

### Bug Fixes
- fix: keep Viewed stable on compact sticky hunk headers by @Pon57 in https://github.com/Pon57/HunkMark/pull/63
### General Changes
- test: reduce regression test overhead by @Pon57 in https://github.com/Pon57/HunkMark/pull/65

## [v3.2.1](https://github.com/Pon57/HunkMark/compare/v3.2.0...v3.2.1) - 2026-10-02

### Bug Fixes
- fix: validate project release versions consistently by @Pon57 in https://github.com/Pon57/HunkMark/pull/56
- fix: validate manifest permissions and execution scope by @Pon57 in https://github.com/Pon57/HunkMark/pull/57
- fix: stop stale content scripts when the extension disconnects by @Pon57 in https://github.com/Pon57/HunkMark/pull/62
### Enhancements
- ci: harden release packaging by @Pon57 in https://github.com/Pon57/HunkMark/pull/59
- ci: package extension before merge by @Pon57 in https://github.com/Pon57/HunkMark/pull/60
- perf: skip diff refreshes for hash-only navigation by @Pon57 in https://github.com/Pon57/HunkMark/pull/61
### General Changes
- docs: clarify retention cleanup timing by @Pon57 in https://github.com/Pon57/HunkMark/pull/54
- docs: link installation instructions to Chrome Web Store by @Pon57 in https://github.com/Pon57/HunkMark/pull/58

## [v3.2.0](https://github.com/Pon57/HunkMark/compare/v3.1.1...v3.2.0) - 2026-10-01

### Bug Fixes
- perf: avoid full refresh for file comments by @Pon57 in https://github.com/Pon57/HunkMark/pull/36
- perf: keep large diff loading responsive by @Pon57 in https://github.com/Pon57/HunkMark/pull/38
- fix: coalesce large diff settlement scans by @Pon57 in https://github.com/Pon57/HunkMark/pull/40
- fix: preserve context expansion reviews during diff loading by @Pon57 in https://github.com/Pon57/HunkMark/pull/41
- fix: prevent line Viewed controls from overlapping comments by @Pon57 in https://github.com/Pon57/HunkMark/pull/52
- fix: restore Viewed diffs without a full-page refresh by @Pon57 in https://github.com/Pon57/HunkMark/pull/53
### Enhancements
- refactor: unify diff discovery preparation by @Pon57 in https://github.com/Pon57/HunkMark/pull/39
- perf: skip redundant context baseline validation by @Pon57 in https://github.com/Pon57/HunkMark/pull/48
- perf: scope file mutation cleanup to affected roots by @Pon57 in https://github.com/Pon57/HunkMark/pull/49
- perf: stabilize sticky hunk scrolling and diff refreshes by @Pon57 in https://github.com/Pon57/HunkMark/pull/51
### General Changes
- test: clean up timed-out extension startup by @Pon57 in https://github.com/Pon57/HunkMark/pull/47
### Dependency Updates
- chore(deps): update songmu/tagpr action to v1.20.2 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/42
- chore(deps): update songmu/tagpr action to v1.20.3 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/43
- chore(deps): update songmu/tagpr action to v1.20.4 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/45
- chore(deps): update dependency jsdom to v30.1.1 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/44
- chore(deps): update songmu/tagpr action to v1.21.0 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/50

## [v3.1.1](https://github.com/Pon57/HunkMark/compare/v3.1.0...v3.1.1) - 2026-08-22

### Enhancements
- perf: reduce large diff interaction overhead by @Pon57 in https://github.com/Pon57/HunkMark/pull/33
### General Changes
- docs: simplify store screenshots by @Pon57 in https://github.com/Pon57/HunkMark/pull/35

## [v3.1.0](https://github.com/Pon57/HunkMark/compare/v3.0.0...v3.1.0) - 2026-08-20

### Bug Fixes
- fix: preserve review state across concurrent tabs by @Pon57 in https://github.com/Pon57/HunkMark/pull/15
- Fix official Viewed reconciliation across concurrent updates by @Pon57 in https://github.com/Pon57/HunkMark/pull/17
- Restore review metadata during failed storage mutations by @Pon57 in https://github.com/Pon57/HunkMark/pull/18
- Fix review-state flicker when GitHub reveals diffs by @Pon57 in https://github.com/Pon57/HunkMark/pull/20
- Fix Load Diff reveal restoration loops by @Pon57 in https://github.com/Pon57/HunkMark/pull/26
- fix: preserve review state across context expansion by @Pon57 in https://github.com/Pon57/HunkMark/pull/27
- fix: fall back from blank file visibility labels by @Pon57 in https://github.com/Pon57/HunkMark/pull/29
- Fix settings menu focus restoration by @Pon57 in https://github.com/Pon57/HunkMark/pull/31
### Enhancements
- Reduce line-control DOM overhead by @Pon57 in https://github.com/Pon57/HunkMark/pull/19
- Reduce work when revealing large diffs by @Pon57 in https://github.com/Pon57/HunkMark/pull/21
- feat: add sticky hunk headers by @Pon57 in https://github.com/Pon57/HunkMark/pull/25
- perf: avoid full-page restore for detached reveals by @Pon57 in https://github.com/Pon57/HunkMark/pull/28
- Add compact settings menu and GitHub Viewed sync toggle by @Pon57 in https://github.com/Pon57/HunkMark/pull/30
### General Changes
- feat: share completed hunk state across diff layouts by @Pon57 in https://github.com/Pon57/HunkMark/pull/32
### Dependency Updates
- chore(deps-dev): bump undici from 7.28.0 to 7.29.0 by @dependabot[bot] in https://github.com/Pon57/HunkMark/pull/24
- chore(deps): update dependency jsdom to v30 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/23

## [v3.0.0](https://github.com/Pon57/HunkMark/compare/v2.0.0...v3.0.0) - 2026-07-24

### Breaking Changes
- fix!: harden persisted review identifiers by @Pon57 in https://github.com/Pon57/HunkMark/pull/11
### Bug Fixes
- fix: refresh immediately on file diff visibility changes by @Pon57 in https://github.com/Pon57/HunkMark/pull/14
- fix: reconnect when extension storage disappears by @Pon57 in https://github.com/Pon57/HunkMark/pull/13

## [v2.0.0](https://github.com/Pon57/HunkMark/compare/v1.0.1...v2.0.0) - 2026-07-24

### Breaking Changes
- Remove GitHub account scoping from review state by @Pon57 in https://github.com/Pon57/HunkMark/pull/9

## [v1.0.1](https://github.com/Pon57/HunkMark/compare/v1.0.0...v1.0.1) - 2026-07-23

### Bug Fixes
- fix: stabilize review controls across GitHub diff updates by @Pon57 in https://github.com/Pon57/HunkMark/pull/3
### General Changes
- chore: set up tagpr release management by @Pon57 in https://github.com/Pon57/HunkMark/pull/1
- Configure Renovate by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/4
- docs: add English README and clarify extension metadata by @Pon57 in https://github.com/Pon57/HunkMark/pull/7
- chore: track Active LTS Node.js and polish Japanese READM by @Pon57 in https://github.com/Pon57/HunkMark/pull/8
### Dependency Updates
- Update dependency node to v24 by @renovate[bot] in https://github.com/Pon57/HunkMark/pull/5

## 1.0.0 - 2026-07-23

Initial public release.

### Added

- Hunk-level and line-level Viewed controls on GitHub pull request diffs
- Drag selection for marking or unmarking multiple changed lines
- Linked and independent split-diff operation
- Hunk collapse and automatic collapsing of completed hunks
- Per-file and page-wide review progress
- One-way synchronization to GitHub's file-level Viewed state wherever GitHub exposes the control
- Local persistence across reloads and GitHub client-side navigation
- Responsive bottom clearance for the fixed progress panel

### Reliability

- Supports GitHub's signed-in React/grid diff and legacy table diff
- Ignores context lines during line selection
- Preserves manual removal of GitHub's file-level Viewed state
- Distinguishes explicit manual removal from GitHub resetting Viewed after later commits
- Waits for asynchronous GitHub file-level Viewed re-renders before reconciling state
- Locks line and hunk controls while their stored state is loading or saving
- Debounces DOM refresh work and scopes fallback hunk discovery to diff containers
- Ignores extension-owned and diff-unrelated DOM mutations to avoid unnecessary full-page rescans
- Skips diff-mutation inspection entirely outside pull-request diff routes
- Checks retention on each supported review-page activation and, on later refreshes of that page, after at least 24 hours since the last successful check; enforces the 25,000-entry bound after later writes and cross-tab storage changes
- Reduces repeated row lookup and line fingerprint work during large diff discovery
- Resets hunk and line state only for the currently displayed commit range
- Isolates All commits and each range chosen with Select commits to view
- Keeps unique lines reviewed after new commits only while their changed block and semantic context remain stable, and fails closed when identical-line counts change
- Preserves line state when GitHub merges or splits hunk boundaries
- Fails closed when a reviewed line moves to a different semantic context or gains security-significant invisible Unicode
- Separates saved review state by the active GitHub login without storing the raw login name
- Ignores line marks that do not carry semantic-context evidence instead of restoring them
- Blocks automatic GitHub Viewed synchronization while diff content is unresolved or rendered hunks are not fully mapped
- Pins GitHub Actions dependencies to full commit SHAs
- Produces deterministic release ZIPs with a SHA-256 checksum
- Attaches the ZIP and checksum to GitHub Releases when they are published
- Tracks one last-access time per account-and-pull-request context at most once per 24 hours and removes all saved ranges of still-inactive contexts as a complete unit after more than 180 days when HunkMark runs cleanup; refreshes access for the displayed context before checking expiration, preserving its still-saved state under the retention rule
- Enforces the 25,000-entry bound by evicting least recently accessed whole account-and-pull-request contexts instead of partial range or line state
- Covers unified and split diffs, persistence, drag shrinking, commit-range switching, view-scoped reset, persisted official Viewed suppression, post-write storage eviction, non-review-route mutation filtering, and GitHub DOM replacement with automated DOM integration tests

### Presentation

- Reworked the extension icon into a higher-contrast design that remains legible at 16 px and on dark browser chrome
- Updated the Chrome Web Store promotional tile to use the simplified icon
