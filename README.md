# homebrew-agenttrack
Homebrew tap for [AgentTrack](https://github.com/alfaXphoori/AgentTrack)

## Install

```bash
brew install alfaXphoori/agenttrack/atrack
atrack autostart install   # start the background watchers
```

## Switching from the formula to the cask

`atrack` used to be a Homebrew formula and is now a cask. If you installed the formula, run these commands once:

```bash
brew uninstall --formula --force atrack
brew reinstall --cask alfaXphoori/agenttrack/atrack
atrack autostart install
```

Uninstall the formula first. If you only install the cask, the `atrack` command keeps running the old version. Your AgentTrack logs and settings are not affected.
