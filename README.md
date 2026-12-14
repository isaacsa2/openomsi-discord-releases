# 🚀 openOMSI Discord Release Center

<div align="center">
  <img src="assets/release-center-banner.svg" alt="openOMSI Discord Release Center — by isaacsa2" width="100%">
  <p><strong>Release announcements that look as good as the releases themselves.</strong></p>
  <p>Automatically tracks official openOMSI releases and delivers clean, structured announcements to Discord through a channel webhook.</p>
  <p>
    <a href="https://github.com/isaacsa2/openomsi-discord-releases/actions/workflows/announce.yml"><img alt="Release announcer" src="https://github.com/isaacsa2/openomsi-discord-releases/actions/workflows/announce.yml/badge.svg"></a>
    <a href="https://github.com/isaacsa2/openomsi-discord-releases/actions/workflows/tests.yml"><img alt="Tests" src="https://github.com/isaacsa2/openomsi-discord-releases/actions/workflows/tests.yml/badge.svg"></a>
    <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
    <img alt="Webhook only" src="https://img.shields.io/badge/Discord-webhook--only-5865F2?logo=discord&logoColor=white">
    <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-green.svg"></a>
  </p>
</div>

---

## ✨ Overview

The Release Center watches [openOMSI's official GitHub Releases](https://github.com/openOMSI-org/openOMSI/releases) and publishes one carefully formatted Discord embed for each newly published stable or beta release.

It is deliberately **webhook-first**: the configured deployment sends messages directly through a Discord channel webhook. It does not need a Discord bot, bot application, hosted server, database, paid service, or external AI API.

### At a glance

| Capability | Behavior |
|---|---|
| Release tracking | Stable releases and pre-releases; drafts are ignored |
| Delivery | One Discord webhook message per release |
| Schedule | Every 15 minutes (96 scheduled checks per day) |
| Downloads | Links only to assets actually attached to the official release |
| Changelog | Preserves release notes and groups changes into readable sections |
| Updates | Edits the original Discord message when the release track, visible notes or assets change |
| State | Tracks release IDs, message IDs and fingerprints in the repository |
| Health | Validates the webhook even when there is nothing new to announce |
| Diagnostics | Opens or updates one GitHub issue when the workflow fails |

## 🖼️ What gets published

Each announcement is designed to be easy to scan without losing the useful details:

- **Release identity:** version, stable/beta track and publication date, with a channel-specific introduction.
- **Changelog:** highlights grouped into new features, improvements, bug fixes, security/project changes and known issues. Automated VirusTotal reports remain on GitHub and are omitted from Discord.
- **Platform downloads:** official Windows, Linux, macOS, Android and dedicated-server assets, when present. A dedicated download section and one link per line make packages easier to scan on desktop and mobile.
- **Release comparison:** a link to the changes since the preceding published version.
- **Bug reporting:** direct links to the openOMSI issue tracker and the configured Discord report channel.
- **Attribution:** the embed footer is signed **by isaacsa2**.

The embed color also communicates the release state: blue for stable, amber for beta/pre-release and red when the release notes identify a critical security or breaking-change notice.

## ⏱️ Schedule

GitHub Actions checks every 15 minutes, at minutes **07, 22, 37 and 52** of each hour (UTC and Bahia/Brasília local time). The schedule is offset from the top of the hour to reduce queue contention.

GitHub scheduled workflows are best-effort, not real-time. A run may start a little later than its scheduled minute.

## 🔌 How it works

```mermaid
flowchart TD
    A["Official openOMSI GitHub Releases"] --> B["GitHub Actions · 15 min"]
    B --> C["Fetch and filter published releases"]
    C --> D["Validate Discord channel webhook"]
    D --> E["Build release embed and asset links"]
    E --> F["Discord channel webhook"]
    F --> G["Post new message or edit the existing one"]
    G --> H["Save release and message state"]
    H --> I["state/announced.json"]
    B --> J["Offline test suite"]
    J --> E
```

## ⚙️ Configuration

The scheduled workflow is configured in [`.github/workflows/announce.yml`](.github/workflows/announce.yml).

| Setting | Current value | Purpose |
|---|---|---|
| `DISCORD_THREAD_MODE` | `webhook` | Sends a single webhook embed; no thread or bot is created |
| `DISCORD_REPORT_CHANNEL_ID` | `1554233571764346940` | Adds a link to the bug-report channel; it is not the delivery destination |
| `SOURCE_REPOSITORY` | `openOMSI-org/openOMSI` | Repository whose releases are monitored |
| `ANNOUNCE_PRERELEASES` | `true` | Includes beta/pre-release versions |
| `EDIT_RELEASE_UPDATES` | `true` | Updates an existing post when official release notes or assets change |
| `WORKFLOW_MODE` | `check` | Normal scheduled operation |

### Required secret

Configure this repository secret:

1. Open **Settings → Secrets and variables → Actions**.
2. Select **New repository secret**.
3. Set the name to `DISCORD_WEBHOOK_URL`.
4. Paste the channel webhook URL as its value.

Keep the URL private. It grants access to post through that webhook. The secret is never written to the repository or printed in workflow logs.

The workflow receives `GITHUB_TOKEN` from GitHub Actions. Its declared permissions allow it to update the release state and manage the automated diagnostic issue. **No Discord bot token is needed in webhook mode.**

## 🧭 Manual workflow modes

Open **Actions → Announce openOMSI releases on Discord → Run workflow**.

| Mode | What it does |
|---|---|
| `check` | Validates the webhook, announces new releases and synchronizes existing posts |
| `preview_latest` | Prints the latest announcement payload without sending it |
| `test_webhook` | Sends a clearly marked test announcement |
| `healthcheck` | Checks GitHub and webhook connectivity without posting |

## 🛡️ Reliability and safety

- **No accidental pings:** user, role, `@everyone` and `@here` mentions from release notes are neutralized; Discord allowed mentions are disabled.
- **No invented downloads:** links are built only from real assets published on the release.
- **No duplicate-on-edit behavior:** changed announcements, including beta-to-stable promotions of the same GitHub release, are patched in place. The title, track and color follow current release metadata; scan-only updates do not trigger edits. Existing tracked messages are refreshed once after an announcement format version change. A confirmed Discord 404 is recorded for manual recovery; the workflow does not repost the missing message.
- **Webhook identity protection:** the stored webhook ID is checked before editing old messages, preventing a new webhook from being used to edit messages created by another one.
- **Secret-safe errors:** webhook URLs, tokens, request headers and request bodies are not included in friendly error messages.
- **Bounded retries:** transient Discord errors and rate limits are retried with limits.
- **Failure visibility:** a single diagnostic issue is opened or updated after a failed run and closed after a successful recovery.

The state file is committed after accepted actions. Discord and GitHub do not provide a shared transaction, so a network interruption between sending a message and saving its ID can still produce a duplicate on a later retry. The project does not claim an impossible exactly-once guarantee.

> **Important:** GitHub may disable scheduled workflows in public repositories after 60 days without repository activity. Check the Actions tab periodically.

## 🧪 Development

Requirements: Python 3.12. The project uses the Python standard library.

Run the offline test suite:

```bash
python -m unittest discover -s tests -v
```

### Project layout

| Path | Responsibility |
|---|---|
| `.github/workflows/announce.yml` | 15-minute schedule, manual modes and diagnostics |
| `.github/workflows/tests.yml` | Pull-request test workflow |
| `scripts/announce_release.py` | GitHub release polling, filtering, state and synchronization |
| `scripts/discord_delivery.py` | Embed formatting, download links and webhook delivery |
| `state/announced.json` | Release history and Discord message references |
| `tests/` | Offline regression tests and mocked delivery scenarios |

## 📜 License and project status

Licensed under the [MIT License](LICENSE).

This is a community-maintained automation for openOMSI announcements. It is **not** an official openOMSI release publisher and does not build or distribute game binaries.

---

<div align="center">
  <strong>Built and maintained by <a href="https://github.com/isaacsa2">isaacsa2</a></strong><br>
  <sub>openOMSI Discord Release Center</sub>
</div>
