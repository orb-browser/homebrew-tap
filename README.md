# Orb Homebrew Tap

Official [Homebrew](https://brew.sh) tap for [Orb](https://orb.surf), a free Mac browser with Spaces, split view, a command bar, and a built-in content blocker.

- **Requires:** Apple silicon Mac (M1 or later), macOS 14 Sonoma or later
- **Signed & notarized:** Developer ID signed (`7VA9646HSG`) and notarized by Apple
- **Updates:** Automatic in-app updates via Ed25519-signed Sparkle feed

## Install

```sh
brew install --cask orb-browser/tap/orb
```

> **Homebrew 7+ note:** Homebrew requires trusting third-party cask taps on first use. If prompted, run:
> ```sh
> brew trust orb-browser/tap
> brew install --cask orb-browser/tap/orb
> ```

## Verify Signature

```sh
spctl -a -vv /Applications/Orb.app
```

## Uninstall

To remove `/Applications/Orb.app` only (keeping your profile and Spaces in `~/Library/Application Support/Orb`):

```sh
brew uninstall --cask orb-browser/tap/orb
```

To remove Orb along with all local data, caches, and preferences:

```sh
brew uninstall --zap --cask orb-browser/tap/orb
```

## Links

- Website: <https://orb.surf>
- Changelog: <https://orb.surf/changelog/>
- Privacy Policy: <https://orb.surf/privacy/>
- Security Policy: <https://orb.surf/security/>
