<div align="center">

# Pi Integrated Review Environment

**Browse Git changes, leave inline comments, and review them with your Pi agent.**

[![CI](https://github.com/arro000/pi-integrated-review-environment/actions/workflows/ci.yml/badge.svg)](https://github.com/arro000/pi-integrated-review-environment/actions/workflows/ci.yml)
[![Pi](https://img.shields.io/badge/Pi-1.9.1%2B-blue)](https://pi.dev)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

![Pi Integrated Review Environment — browse diffs, comment, and hand off to your agent](assets/pi-review-preview.png)

</div>

## Why use it?

A long diff is hard to navigate, and a review prompt alone doesn't tell your agent what caught your eye. Pi Integrated Review Environment gives you a terminal diff viewer where you can move between files, mark the lines you want to discuss, and hand that context to the agent in your current [Pi](https://pi.dev) session.

- **Open the original immediately.** Browse a commit, a range, or your staged and unstaged changes in unified or side-by-side view.
- **Read a shorter diff when it helps.** Generate a reading diff with a model already authenticated in Pi, then switch back to the untouched original whenever you need it.
- **Comment on a line or selection.** Attach a question to the exact code that prompted it, including a selection spanning several lines.
- **Hand off to the agent.** Pi gets your comments and paths to both diffs, with instructions to verify findings against the original changes and repository source.

## Install

You need the interactive Pi 1.9.1+ TUI, Node.js 24+, Go 1.24.13+, and Git. Go runs the bundled bridge from source when no trusted prebuilt helper is available.

```bash
pi install git:github.com/arro000/pi-integrated-review-environment
```

To try it for one session instead:

```bash
pi -e git:github.com/arro000/pi-integrated-review-environment
```

**Upgrading?** Remove the old source first to avoid loading the extension twice: `pi remove npm:@andreaarrighi/pi-meat` for the old npm release, or `pi remove git:github.com/arro000/pi-review` for the previous Git source. Your cache and settings are reused, and `/meat`, `/meat-settings`, and `Ctrl+Shift+M` still work. The new npm package name is `@arro000/pi-integrated-review-environment`; use Git until the first release under that name.

## Start a review

1. Start Pi in a Git repository with an authenticated model. Run `/review`, choose the changes, and select **Explore changes** to browse first.
2. Use `n` / `p` to jump between files, `s` to change layout, and `Tab` to switch between the original and reading diffs. The original opens while the reading diff is generated.
3. Press `c` or click a line to comment. To quote a selection, drag across the text and right-click. Press `Enter` to save a comment or `Esc` to cancel.
4. Once the reading diff is ready, press `r` to hand the review and your comments to Pi. The reading diff is a guide, not evidence on its own: verify findings against the original.

Press `?` for viewer controls. `q` closes the viewer. If generation fails, `Enter` or `R` retries it.

### Open a diff directly

```text
/review HEAD
/review staged
/review worktree
/review all
/review main...HEAD
/review HEAD --fresh
```

`worktree` (or `w`) shows unstaged changes; `all` includes staged and unstaged changes. Use any Git revision or range, and add `--fresh` to bypass a matching cached reading diff.

## Settings and privacy

Use `/review-settings` (or `/review settings`) to choose an independent model and thinking level for reading diffs without changing Pi's active settings. Generation starts when the viewer opens by default. In `on-demand` mode, switch to **Reading** and press `Enter` to start it. Background pre-processing is off by default; enabling it sends new committed diffs to your provider without asking each time.

Pi Integrated Review Environment sends the selected diff to the configured provider to build a reading diff. That call has no repository read or grep tools. The subsequent review is a regular Pi agent turn and can use the tools available in your session. Pi packages run with your user permissions.

Original and reading diffs are cached as plaintext under `~/.pi/agent/cache/pi-meat/`; settings remain at `~/.pi/agent/pi-meat.json` for compatibility. See [Privacy and data flow](docs/PRIVACY.md) for storage, retention, and provider boundaries.

## Development

```bash
git clone https://github.com/arro000/pi-integrated-review-environment.git
cd pi-integrated-review-environment
npm ci
npm run release:check
pi -e .
```

- [`extensions/pi-review/`](extensions/pi-review/) — commands, viewer, model adapter, and cache.
- [`bridge/`](bridge/) — Go bridge for reading-diff generation.
- [`test/`](test/) — TypeScript tests for the viewer, bridge protocol, and local data.

See the [architecture](docs/ARCHITECTURE.md), [changelog](CHANGELOG.md), [contribution guide](CONTRIBUTING.md), and [support guide](SUPPORT.md). Report vulnerabilities privately as described in the [security policy](SECURITY.md).

## License

[Apache-2.0](LICENSE). Pi Integrated Review Environment is an independent Pi extension. It uses Meat internally for reading-diff generation; see [NOTICE](NOTICE) for attribution.
