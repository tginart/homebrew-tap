# Blade Runner Homebrew tap

Install Blade Runner on Apple Silicon macOS:

```sh
brew install tginart/tap/bladerunner
bladerunner --version
```

Upgrade or remove the package:

```sh
brew update
brew upgrade tginart/tap/bladerunner
brew uninstall bladerunner
```

This tap installs the prebuilt, SHA-256-verified CLI from
[Blade Runner releases](https://github.com/tginart/bladerunner/releases).
Intel macOS is not supported.

User credentials, sessions, and configuration remain under `~/.bladerunner`
or `BLADERUNNER_HOME`. The launcher links the packaged skills and agents
into that directory. It preserves an existing bundle at
`bundled.before-homebrew`. If you used the shell installer, ensure Homebrew's
`bin` comes before `~/.bladerunner/bin` in your `PATH`.

Formula updates are generated and tested automatically after each release by
[the upstream release workflow](https://github.com/tginart/bladerunner/blob/main/.github/workflows/homebrew.yml).
The template and generator live in
[`packaging/homebrew`](https://github.com/tginart/bladerunner/tree/main/packaging/homebrew).
