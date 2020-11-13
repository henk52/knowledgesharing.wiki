# Bash cook book

## Introduction

### References

* https://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-8.html


#### get path to this script

```
SCRIPTPATH="$( cd "$(dirname "$0")" >/dev/null 2>&1 ; pwd -P )"
```

#### Capture output of shell command in variable
See: https://stackoverflow.com/questions/4651437/how-do-i-set-a-variable-to-the-output-of-a-command-in-bash

```
OUTPUT=$(ls -1)
```


#### Functions
See: https://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO-8.html

```
function hello {
    echo Hello!
}
```

Parameters are accessible via $1, $2 etc
