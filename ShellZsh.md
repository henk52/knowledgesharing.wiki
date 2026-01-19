# ZSH cookbok



```bash
title() {
  [[ -t 1 ]] && print -Pn "\e]0;$*\a"
}
```
