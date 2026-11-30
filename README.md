# homebrew-deskjockey

Homebrew tap for [Deskjockey](https://github.com/JeroenvdV/Deskjockey) — a macOS menu bar app that saves and restores multi-monitor display arrangements.

## Install

```bash
brew tap JeroenvdV/deskjockey
brew install --cask deskjockey
```

## Upgrade

```bash
brew upgrade --cask deskjockey
```

## Uninstall

```bash
brew uninstall --cask deskjockey
```

To also remove saved data and logs:

```bash
brew uninstall --cask --zap deskjockey
```

## How This Setup Works

This setup distributes a macOS `.app` bundle through a public GitHub repository and a custom Homebrew tap.

### Tap repository naming and layout

- Name the tap repository `homebrew-<name>` (here: `homebrew-deskjockey`).
- Place the cask definition at `Casks/<token>.rb` (here: `Casks/deskjockey.rb`).
- `brew tap <owner>/<name>` resolves to `github.com/<owner>/homebrew-<name>` automatically.
- **Problem solved:** Distribute your app through Homebrew without approval from the official `homebrew-cask` repository.

### GitHub Releases and SHA-256 verification

- Package the built `.app` bundle as a `.zip` file and attach it to a GitHub Release tagged `vX.Y.Z`.
- Point `url` in the cask to `https://github.com/<owner>/<app-repo>/releases/download/v#{version}/<App>.zip`.
- Compute the archive checksum with `shasum -a 256 <App>.zip` and store it in `sha256`.
- **Problem solved:** Host release binaries with version history, verify download integrity, and enable `brew upgrade --cask`.

### Ad-hoc signing and Gatekeeper quarantine

- macOS attaches the `com.apple.quarantine` attribute to downloaded archives.
- Gatekeeper blocks apps that lack an Apple Developer ID signature and notarization.
- The cask `postflight` block runs `/usr/bin/xattr -cr` on the installed `.app` bundle to clear quarantine automatically.
- **Problem solved:** Users launch an ad-hoc signed app without Gatekeeper prompts or manual `xattr` commands.
- **Company Mac caveat:** Managed devices (MDM) can block unsigned apps or restrict quarantine removal. In that environment, sign and notarize the app with an Apple Developer ID and remove the `postflight` block.

### Clean data removal (`zap`)

- The `zap trash:` block lists paths such as `~/Library/Application Support/<App>` and `~/Library/Logs/<App>`.
- **Problem solved:** `brew uninstall --cask --zap` removes local app state cleanly.

### Releasing a new version

1. Zip `<App>.app` and compute `shasum -a 256 <App>.zip`.
2. Create a GitHub Release tagged `vX.Y.Z` on the app repository and attach the `.zip` file.
3. Update `version` (without the `v` prefix) and `sha256` in `Casks/<token>.rb`.
4. Commit and push the tap repository.

## Writing Install Instructions in the Main Repo

After the tap is live, add an Install section to the main app repository's `README.md`.

- Drop the `homebrew-` prefix from the tap repository name in `brew tap`.
- Drop the `.rb` extension from `Casks/<token>.rb` in `brew install --cask`.
- Show install, upgrade, and uninstall commands. You can also show the single-command form `brew install --cask <owner>/<name>/<token>`.
- Add a manual fallback that links to GitHub Releases. If the app uses ad-hoc signing, include `xattr -cr /Applications/<App>.app` in that fallback.

Example template for the main app `README.md`:

````markdown
## Install

### Homebrew (recommended)

```bash
brew tap <owner>/<name>
brew install --cask <token>
```

Or in one command:

```bash
brew install --cask <owner>/<name>/<token>
```

Upgrade later with:

```bash
brew upgrade --cask <token>
```

### Manual download

1. Download `<App>.zip` from the [GitHub Releases](https://github.com/<owner>/<app-repo>/releases) page.
2. Unzip it and move `<App>.app` to `/Applications`.
3. If the app uses ad-hoc signing, clear the quarantine attribute:

```bash
xattr -cr /Applications/<App>.app
```
````
