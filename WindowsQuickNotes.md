

### Developing Linux apps on Windows

See: https://devblogs.microsoft.com/commandline/an-in-depth-tutorial-on-linux-development-on-windows-with-wsl-and-visual-studio-code/

## Tricks

#### Unpack install packages

* msiexec /a "wsl_update_x64.msi" /qb TARGETDIR="C:\temp"

## Tools

* https://docs.microsoft.com/en-us/windows/terminal/

## WSL

### WSL 2

* https://winaero.com/update-from-wsl-to-wsl-2-in-windows-10/
* https://docs.microsoft.com/en-us/windows/wsl/install-win10

### Docker

* https://nickjanetakis.com/blog/a-linux-dev-environment-on-windows-with-wsl-2-docker-desktop-and-more
* https://www.nextofwindows.com/running-docker-inside-ubuntu-with-wsl2-windows-10

#### d

* sudo usermod -a -G docker $USER
* sudo dockerd
* 