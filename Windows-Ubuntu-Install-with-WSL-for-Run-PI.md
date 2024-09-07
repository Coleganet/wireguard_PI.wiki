Your list may be different once new distributions become available.

You can install a version using a NAME from the output:

`> wsl --install -d Ubuntu-24.04`

You’ll see an indicator of the installation progress in the terminal:

`Installing: Ubuntu 24.04 LTS`
`[==========================72,0%==========                 ]`

Use wsl -l -v to see all your currently installed distros and the version of WSL they are using:

`  NAME            STATE           VERSION`

  `Ubuntu-20.04    Stopped         2`

`* Ubuntu-24.04    Stopped         2`

Note on installing images without the Microsoft Store

If you do not have access to the Microsoft Store or need to install a custom image it is possible to import a distribution as a tar file:

> wsl --import <DistroName> <InstallLocation> <InstallTarFile>

Appx and MSIX packages for a given distro can also be downloaded and installed. Please refer to Microsoft’s documentation for more detailed information on these installation methods:

 `   [Importing Linux distributions](https://learn.microsoft.com/en-us/windows/wsl/use-custom-distro)`

   ` [Installing distributions without the Microsoft Store](https://learn.microsoft.com/en-us/windows/wsl/install-manual#downloading-distributions)`

Warning

`## You should always try to use the latest LTS release of Ubuntu, as it offers the best security, reliability and support when using Ubuntu WSL.`

`## Currently we do not have a recommended store for downloading tar and Appx/MSIX files for Ubuntu distros.`

Run and configure Ubuntu

To open an Ubuntu 24.04 terminal run the following command in PowerShell:

`> ubuntu2404.exe `

Congratulations, you now have an Ubuntu terminal running on your Windows machine.

apt-get update & apt-get-upgrade

sudo su

identify whith your user and password linux. Make sure is not teh seam of windows or you start troubles

`wget https://github.com/microsoft/WSL2-Linux-Kernel/archive/refs/tags/linux-msft-wsl-6.6.36.6.tar.gz`


Build Instructions

Instructions for building an x86_64 WSL2 kernel with an Ubuntu distribution are as follows:

    Install the build dependencies:
    $ sudo apt install build-essential flex bison dwarves libssl-dev libelf-dev cpio

    Modify WSL2 kernel configs (optional):
    $ make menuconfig KCONFIG_CONFIG=Microsoft/config-wsl

    Loadable module support is disabled when using a custom built kernel. Set any modules you want to be built-in before building.

    Build the kernel using the WSL2 kernel configuration:
    $ make KCONFIG_CONFIG=Microsoft/config-wsl



