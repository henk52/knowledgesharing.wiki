# Introduction

# Purpose

Describe Ubuntu administrator quick notes.

# General commands

* `lsb_release -sc` : get the name of the release.

# Repo / Packages
* https://help.ubuntu.com/community/Repositories/Ubuntu
* https://help.ubuntu.com/community/Repositories/CommandLine
* https://wiki.debian.org/SecureApt

## Tools
* scanpackages: Generate the `Packages` db file used by the `apt-get install`.
  * `sudo apt-get install dpkg-dev `
    * http://ubuntuforums.org/showthread.php?t=778188
    * Uses quite a lot of packages; like gcc
    * http://manpages.ubuntu.com/manpages/jaunty/man1/dpkg-scanpackages.1.html
* apt-get
  * `sudo apt-get clear`: Clear the /var/cache/apt/archives
* apt-cache
* dpkg

## Repo Cookbook



### Create your own repo

* https://help.ubuntu.com/community/Repositories/Personal
* https://help.ubuntu.com/community/AptGet/Offline/Repository

#### Downloading packages to a local repo
* `sudo apt-get install --downloadonly PKG`
  * http://stackoverflow.com/questions/4419268/how-do-i-download-a-package-from-apt-get-without-installing-it
* /var/cache/apt/archives/
  * This is where the downloaded files are stored.

e.g.:
```
wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install --download-only jenkins
```

#### Generate the Pakcages index file for the local repo

#### Adding a key to the package key chain