<div align="center">

<h1>ING for Homebrew</h1>

**Install ING on macOS and Linux with Homebrew.**

[Website](https://uniqueoss.com) · [Issues](https://github.com/uniqueopensource/homebrew-ing/issues)

[![GitHub stars](https://img.shields.io/github/stars/uniqueopensource/homebrew-ing?logo=github&label=stars&color=F5B301)](https://github.com/uniqueopensource/homebrew-ing/stargazers)
[![License](https://img.shields.io/badge/license-Apache%202.0-2EA44F)](LICENSE)

</div>

Official UniqueOSS tap for [ING](https://github.com/uniqueopensource/ING), a local tool for requirement graphs and verified change-impact planning. This is an independent tap, not part of Homebrew Core.

## Install

```sh
brew install uniqueopensource/ing/ing
ing --version
ing doctor
```

The formula installs the published ING 0.1.2 testing release, pins its SHA-256, and uses Homebrew's Python 3.13.

### Verified CLI qualification

| Platform | Result | Evidence |
|---|---|---|
| macOS 15 (Apple Silicon) | Passed | [Qualification run 51339077173](https://github.com/uniqueopensource/ING/actions/runs/51339077173) |
| Ubuntu 24.04 (x86-64) | Passed | [Qualification run 51344528298](https://github.com/uniqueopensource/ING/actions/runs/51344528298) |
| Ubuntu 24.04 (ARM64) | Passed | [Qualification run 51344528298](https://github.com/uniqueopensource/ING/actions/runs/51344528298) |
| macOS 15 (Intel) | Not qualified | [Retest run 51344528298](https://github.com/uniqueopensource/ING/actions/runs/51344528298) built ING but Homebrew returned an error linking Python dependencies because of pre-existing runner files; installed CLI tests did not run. |

The Linux tests used the exact public tap formula from commit `d6281ed673cf0ca2f38f88be49555b4ab11b1140`, installed version 0.1.2, passed `brew test`, and verified the released fictional report fixture with Unicode paths, a saved plan and unchanged input files.

To use the optional graphical interface, install matching Tk support:

```sh
brew install python-tk@3.13
ing ui
```

The GUI has not been qualified through this tap. See the [release documentation](https://github.com/uniqueopensource/ING/releases/tag/v0.1.2) for limits and test evidence.

Uninstall with `brew uninstall ing`. This removes the installed package, not your project documents.

Licensed under Apache-2.0.

<!-- CONTRIBUTORS:START -->
<h2>Contributors <a href="https://github.com/uniqueopensource/homebrew-ing/graphs/contributors"><img src="https://raw.githubusercontent.com/uniqueopensource/homebrew-ing/main/.github/contributors/count.svg" alt="2" height="20" align="top"/></a></h2>
<p>
  <a href="https://github.com/KPhanindraReddy" title="KPhanindraReddy"><img src="https://raw.githubusercontent.com/uniqueopensource/homebrew-ing/main/.github/contributors/kphanindrareddy.svg" width="40" height="40" alt="KPhanindraReddy"/></a>
  <a href="https://github.com/claude" title="claude"><img src="https://raw.githubusercontent.com/uniqueopensource/homebrew-ing/main/.github/contributors/claude.svg" width="40" height="40" alt="claude"/></a>
</p>
<!-- CONTRIBUTORS:END -->
