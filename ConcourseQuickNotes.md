# Introduction

## References

* https://concourse-ci.org/
* https://concoursetutorial.com/basics/task-hello-world/

## Commands
* fly execute --target YOUR_TARGET --config YOUR_YAML
  * -c, --config=    The task config to execute
  * short cmd: 'e'
* fly login --target YOUR_TARGET --team-name MY_TEAM  --concourse-url https://concourse.YOUR_ADDR
  * t, --target=     Concourse target name
    * a sort of tag for when you are authenticated against several machines or several teams?
  * -n, --team-name=       Team to authenticate with
* fly logout --target YOUR_TARGET
  * Log out of this session.
* fly sync --target YOUR_TARGET
  * Get the latest version of 'fly' from the server ?
* fly status --target YOUR_TARGET
  * Show if you login is still valid.
* fly targets --target YOUR_TARGET
  * Shows that targets you have defined/used.
