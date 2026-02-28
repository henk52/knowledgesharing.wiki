# Shell cookbook

## Introduction

### Purpose

* [10 CLIs I Can Not Live Without!](https://www.youtube.com/watch?v=7ItANF7eytU)


## CLI tools

### eza

* sudo apt install eza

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
