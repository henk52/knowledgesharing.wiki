# Shell cookbook

## Introduction

### Purpose

### References

- [10 CLIs I Can Not Live Without!](https://www.youtube.com/watch?v=7ItANF7eytU)
- [10 CLI Tools Worth Installing Right Now](https://medium.com/@keshrianjani20/10-cli-tools-worth-installing-right-now-47acb73e7a55)
  - bat - A replacement for cat with syntax highlighting, line numbers, and Git integration.
  - btm - A cross-platform system monitor that replaces top and htop.
  - curlie - curl with HTTPie-style output formatting.
  - fzf - general-purpose fuzzy finder
  - HTTPie - A human-friendly HTTP client for the terminal.
  - jq - A command-line JSON processor.
  - k9s - A terminal UI for Kubernetes
  - lazygit - A terminal UI for Git
  - tldr - Simplified, practical man pages with real examples.
  - zoxide - A smarter cd that learns which directories you actually use.
- [](https://charm.land/)


## CLI tools

### eza

- sudo apt install eza

## Aliases

```bash
alias k='kubectl'
alias kc='kubectl'
alias l='eza -F'
alias la='eza -A'
alias lg='eza --long --git --all --no-permissions --no-filesize --no-user --no-time'
alias ll='eza --long --git --all'
alias lt='eza --long --git --all --sort=modified'
alias m='mplayer -fs -zoom'
alias mk='minikube'
alias tf='terraform'

alias prusa='flatpak run com.prusa3d.PrusaSlicer'
```

### tv - television

- [alexpasmantier/television](https://github.com/alexpasmantier/television)
- [Quick start guide](https://alexpasmantier.github.io/television/getting-started/quickstart/)

#### Installation

See description on the github page?

For older OS, go to cargo instllation

- `cargo install --locked television`
- sudo apt install bat fdclone
- On ubuntu 20
  - sudo ln -s /usr/bin/batcat /usr/bin/bat

Also install

- fd - console-base lightweight file manager
- bat - cat(1) clone with syntax highlighting and git integration

### herdoc

- [Heredocs in Bash! Understanding how they work and a few gotchas. You Suck at Programming #069](https://www.youtube.com/watch?v=-a1VAole01s)
