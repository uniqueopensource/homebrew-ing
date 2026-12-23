# ING Homebrew tap

Official UniqueOSS tap for [ING](https://github.com/uniqueopensource/ING), a local tool for requirement graphs and verified change-impact planning. This is an independent tap, not part of Homebrew Core.

## Install

```sh
brew install uniqueopensource/ing/ing
ing --version
ing doctor
```

The formula installs the published ING 0.1.2 testing release, pins its SHA-256, and uses Homebrew's Python 3.13. The command-line installer and smoke test passed on macOS 15 Apple Silicon in [qualification run 51339077173](https://github.com/uniqueopensource/ING/actions/runs/51339077173). Intel macOS qualification was still running when this tap was published. Homebrew on Linux has not been qualified.

To use the optional graphical interface, install matching Tk support:

```sh
brew install python-tk@3.13
ing ui
```

The GUI has not been qualified through this tap. See the [release documentation](https://github.com/uniqueopensource/ING/releases/tag/v0.1.2) for limits and test evidence.

Uninstall with `brew uninstall ing`. This removes the installed package, not your project documents.

Licensed under Apache-2.0.
