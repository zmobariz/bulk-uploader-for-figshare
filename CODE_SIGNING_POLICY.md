# Code signing policy

Free code signing provided by [SignPath.io](https://signpath.io), certificate by
[SignPath Foundation](https://signpath.org).

> **Status:** applied to the SignPath Foundation open-source programme (November 2026).
> Until the application is approved, Windows releases are **not yet code-signed**; this page will
> be updated when the first signed release ships. Every release is, and will stay, verifiable
> against the Sigstore-signed `SHA256SUMS.txt` (see [ASSURANCE.md](ASSURANCE.md)).

## What is signed
- The Windows release artifacts: `BulkUploaderForFigshare-<version>-setup-win.exe` (per-user
  installer) and `BulkUploaderForFigshare-<version>-portable-win.exe` (portable app).
- They are built only by GitHub Actions ([`.github/workflows/release.yml`](.github/workflows/release.yml))
  from a tagged commit of this public repository, on GitHub-hosted runners. Nothing is built or
  signed on a personal machine.
- Bundled third-party open-source components (Electron, Node.js modules) are not represented as
  this project's code. The macOS and Linux builds are out of scope for this certificate.

## Team roles
This is a single-maintainer project.

| Role | Member |
| --- | --- |
| Committers and reviewers | [Zak Mobariz (@zmobariz)](https://github.com/zmobariz) — see [repository contributors](https://github.com/zmobariz/bulk-uploader-for-figshare/graphs/contributors) |
| Approvers | [Zak Mobariz (@zmobariz)](https://github.com/zmobariz) |

- Changes reach `main` through pull requests, which run the Test and CodeQL checks.
  Contributions from anyone outside the team are reviewed by a reviewer before merge.
- Every signing request is approved manually by an approver, release by release.
- Team members use multi-factor authentication on GitHub and SignPath.

## Privacy policy
This program will not transfer any information to other networked systems unless specifically
requested by the user or the person installing or operating it. In detail:

- **Figshare:** spreadsheet metadata, files and your Figshare personal token are sent only to the
  Figshare API (`*.figshare.com` / `*.figsh.com`, over HTTPS), and only when you start an
  operation. The token is held in memory for the session and never written to disk or logged.
  Figshare's own [privacy policy](https://figshare.com/privacy) applies to that data.
- **Update check (optional):** the app asks the GitHub Releases API (`api.github.com`) whether a
  newer version exists, and the Windows installer / Linux AppImage can download updates from
  GitHub. No token, spreadsheet data or identifier is sent. Disable it with `NO_UPDATE_CHECK=1`.
  GitHub's [privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) applies to those requests.
- No telemetry, analytics or crash reporting. Libraries are bundled; there are no CDN calls.

## Installation and removal
- The Windows installer is per-user (no administrator rights, no services, drivers, scheduled
  tasks or autostart entries) and is removed through **Settings → Apps → Installed apps**.
- The portable app installs nothing; delete the file to remove it.

## Reporting
Report a suspected misuse of the signing certificate, or a security issue, privately via
[GitHub Security Advisories](https://github.com/zmobariz/bulk-uploader-for-figshare/security/advisories/new)
(see [SECURITY.md](SECURITY.md)). You can also contact [SignPath Foundation](https://signpath.org).