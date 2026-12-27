# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Homebrew tap that distributes SourceGit (a Git GUI client) with proper macOS code signing and notarization. The repository automatically:
1. Detects new SourceGit releases from the upstream repository
2. Downloads, signs, and notarizes the macOS app
3. Publishes signed DMG files as GitHub releases
4. Updates the Homebrew cask formula to point to the signed version

The tap URL is `ybeapps/homebrew-sourcegit` and users install with:
```shell
brew tap ybeapps/homebrew-sourcegit
brew install --cask sourcegit
```

## Repository Structure

- `Casks/sourcegit.rb` - Homebrew cask formula that defines how to install SourceGit
- `.github/workflows/update_tap_upon_new_version.yml` - GitHub Actions workflow that automates signing and publishing

## Cask Formula (`Casks/sourcegit.rb`)

The cask formula follows Homebrew's Ruby DSL format:
- `version` - The version number without the 'v' prefix (e.g., "2025.40")
- `sha256` - SHA256 checksum of the DMG file for integrity verification
- `url` - Points to the signed DMG in this repo's GitHub releases (format: `v{VERSION}-signed` tag)
- `app "SourceGit.app"` - Installs the application to `/Applications`
- `zap trash:` - Defines user data locations to remove when uninstalling with `brew zap`

The cask points to signed DMG files hosted in this repository's releases, NOT the upstream SourceGit repository.

## GitHub Actions Workflow

The workflow (`update_tap_upon_new_version.yml`) runs on:
- Schedule: 4 times daily (00:00, 06:00, 12:00, 18:00 UTC)
- Manual trigger: Via workflow_dispatch with optional version override and force update

### Workflow Process

The workflow has five main jobs. Only `sign` can read the Apple secrets, and it waits for manual approval.

1. **detect** (no secrets): fetches the latest release from `sourcegit-org/sourcegit` (or uses the manual version), rejects any version not matching `^v[0-9][0-9A-Za-z._-]{0,30}$`, compares with `Casks/sourcegit.rb`, checks for an existing `{VERSION}-signed` release, and decides whether signing is needed. No approval is requested when nothing needs signing.
2. **download** (no secrets; only the build proof step gets a read-only token): downloads both upstream zips (`sourcegit_{VERSION}.osx-arm64.zip` and `.osx-x64.zip`), rejects zips with entries outside `SourceGit.app/`, `..` paths or symlinks, records their SHA-256 in the run summary, and checks upstream's signed build proof for each zip (only warns unless the repository variable `REQUIRE_BUILD_PROOF` is `true`).
3. **scan** (no secrets, never builds or runs upstream code): from a bare clone of upstream, scans the commits since the cask's version with gitleaks (our config and `.github/gitleaksignore` only) and checks direct NuGet packages against OSV (anything not rated low or moderate blocks; `.github/osv-accepted.txt` lists accepted IDs). Any failure, including OSV being unreachable, skips signing.
4. **sign** (environment `apple-signing`, required reviewer): verifies the zips match the recorded SHA-256, then signs, packages into DMGs, notarizes and staples. Uses a random per-run keychain password.
5. **publish** (`contents: write`): verifies the DMGs match the signed SHA-256, creates the `{VERSION}-signed` release, updates `Casks/sourcegit.rb` and opens the official Homebrew cask bump PR.

Only one run executes at a time (`concurrency`), so a run waiting for approval holds back later scheduled runs.

### Required GitHub Secrets

Environment `apple-signing` (required reviewer, deployments from `main` only). These must NOT also exist as repository secrets:
- `APPLE_CERTIFICATE_BASE64` - Base64-encoded .p12 certificate file
- `APPLE_CERTIFICATE_PASSWORD` - Password for the .p12 file
- `APPLE_IDENTITY` - Developer ID identity name (e.g., "Developer ID Application: Your Name (TEAMID)")
- `APPLE_ID` - Apple ID email for notarization
- `APPLE_APP_PASSWORD` - App-specific password for Apple ID
- `APPLE_TEAM_ID` - 10-character team ID

Repository secret:
- `PAT_FOR_BUMP_HOMEBREW` - token used by `brew bump-cask-pr` for the official Homebrew cask

Tap commits and releases use the built-in `GITHUB_TOKEN`; `GH_TOKEN` and `KEYCHAIN_PASSWORD` are no longer used.

## Making Changes to the Cask

When manually updating the cask formula:
1. Update `version` to match the version number (without 'v' prefix)
2. Update `sha256` with the checksum of the new DMG
3. Update `url` to point to the correct signed release tag and filename
4. Ensure the URL format is: `https://github.com/ybeapps/homebrew-sourcegit/releases/download/v{VERSION}-signed/SourceGit-v{VERSION}-signed.dmg`

The workflow typically handles updates automatically, but manual intervention may be needed if:
- The workflow fails during signing/notarization
- A specific version needs to be published outside the schedule
- Secret credentials need to be rotated

## Testing the Cask Locally

```shell
# Audit the cask for style issues
brew audit --cask sourcegit

# Install locally from this tap
brew install --cask --force ybeapps/sourcegit/sourcegit

# Test uninstall
brew uninstall --cask sourcegit

# Test zap (removes user data)
brew uninstall --zap --cask sourcegit
```

## Debugging Workflow Issues

Common failure points:
- **Version detection fails**: Check GitHub API rate limits or upstream repo accessibility
- **Download fails**: Verify upstream release exists and has the ARM64 zip file
- **Signing fails**: Check certificate expiration, keychain setup, or identity name
- **Notarization fails**: Verify Apple credentials, team ID, app-specific password, or entitlements
- **Push fails**: Verify GH_TOKEN permissions and git configuration

To manually trigger with a specific version:
1. Go to Actions tab
2. Select "Auto Sign and Update SourceGit" workflow
3. Click "Run workflow"
4. Enter version (e.g., "v8.40") or leave empty for latest
5. Check "Force update" to re-sign even if version exists
