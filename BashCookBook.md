# Bash cook book

## Introduction

### References

* https://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-8.html


#### get path to this script

SCRIPTPATH="$( cd "$(dirname "$0")" >/dev/null 2>&1 ; pwd -P )"


#### Functions
See: https://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-8.html

```
function hello {
    echo Hello!
}
```

Parameters are accessible via $1, $2 etc
