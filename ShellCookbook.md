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

- Docker
  - k9s
  - lazydocker
  - dive - 
- git
  - lazygit
- other
  - eza
  - pgcli - postgresql cli
  - mc
  - ag
  - yazi
  - htop
  - lazydns
  - jq
  - yq
  - lazydns
  - gitleaks - https://github.com/gitleaks/gitleaks
  - floci - https://github.com/floci-io/floci

### dive

- [Dive Into Docker part 4: Inspecting Docker Image](https://dev.to/klip_klop/dive-into-docker-part-4-inspecting-docker-image-568o)
- [installing dive](https://github.com/wagoodman/dive#installation)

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

### heredoc

- [Heredocs in Bash! Understanding how they work and a few gotchas. You Suck at Programming #069](https://www.youtube.com/watch?v=-a1VAole01s)

### lazygit

- https://www.freecodecamp.org/news/how-to-use-lazygit-to-improve-your-git-workflow/
- https://github.com/jesseduffield/lazygit


### tmux


- [Tmux cheat sheet — you can do more with your terminal!](https://medium.com/@marizombie/tmux-cheat-sheet-main-commands-to-use-in-your-terminal-e82426674c1c)
- [tmux Cheat Sheet - github](https://gist.github.com/michaellihs/b6d46fa460fa5e429ea7ee5ff8794b96)
- [book: tmux 2 - Productive Mouse-Free Development](https://pragprog.com/titles/bhtmux2/tmux-2/)
- [The Linux Command I Ignored for 10 Years Just Saved Me 3 Hours a Day](https://medium.com/@ArkProtocol1/the-linux-command-i-ignored-for-10-years-just-saved-me-3-hours-a-day-3a40b2781230)

- zoom pane to copy: ctrl+b  z
  - the same to get back.
- split horizontally: ctrl+b  "
- split vartically: ctrl+b  %
- move between panes: ctrl+b then keyboard-arrow
- close window/pane: ctrl+b  x
- exapand pane: ctrl+b + keyboard-arrow

- tmux commands
  - tmux - start
  - tmux new -s work
  - tmux ls - list tmux sessions.
  - tmux attach -t SESSION_ID
    - tmux attach -t work

#### ~/.tmux.conf

```bash
set -g mouse on
```

### tv - television

- [alexpasmantier/television](https://github.com/alexpasmantier/television)
- [Quick start guide](https://alexpasmantier.github.io/television/getting-started/quickstart/)

#### tv - installation

See description on the github page?

For older OS, go to cargo instllation

- `cargo install --locked television`
- sudo apt install bat fdclone
- On ubuntu 20
  - sudo ln -s /usr/bin/batcat /usr/bin/bat

Also install

- fd - console-base lightweight file manager
- bat - cat(1) clone with syntax highlighting and git integration

### yq

- https://dev.to/waylonwalker/install-yq-a-light-weight-yaml-parser-cli-51o7

