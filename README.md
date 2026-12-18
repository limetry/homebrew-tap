# limetry/homebrew-tap

Homebrew tap for the [Limetry](https://limetry.org) CLI (`@limetry/cli`).

## Install

```bash
brew install limetry/tap/limetry
```

Upgrade:

```bash
brew update && brew upgrade limetry
```

On newer Homebrew builds that enforce [tap trust](https://docs.brew.sh/Tap-Trust):

```bash
brew trust limetry/tap
brew install limetry/tap/limetry
```

## Formula source

`Formula/limetry.rb` installs the published npm package `@limetry/cli` (immutable
registry tarball + SHA-256). Stable `v*` tags on `limetry/limetry` bump this
formula via GitHub Actions when `HOMEBREW_TAP_TOKEN` is configured.

## Official Homebrew (`brew install limetry`)

A bare `brew install limetry` (no tap) requires acceptance into
[`homebrew-core`](https://github.com/Homebrew/homebrew-core). That needs Homebrew's
[notability](https://docs.brew.sh/Acceptable-Formulae) bar (typically ≥75 GitHub
stars on the upstream repo, plus stable releases). Until then, use this tap.

## License

MIT — same as Limetry.
