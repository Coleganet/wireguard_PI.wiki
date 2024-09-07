The latest release of Ubuntu (Noble Numbat 24.04 LTS) comes with cloud-init already preinstalled, so you’ll need that specific application to follow this tutorial. Ubuntu 24.04 LTS can be installed from [this link to the Microsoft Store](https://www.microsoft.com/store/productId/9NZ3KLHXDJP5?ocid=pdpshare). A previous version of this tutorial used Ubuntu (Preview), because that comes with the latest in-development features. You can still use it to follow the instructions below, if you prefer.

What you will need
Windows 11 with WSL 2 already enabled

The latest Ubuntu 24.04 LTS application from the Microsoft Store

Write the cloud-config file
Locate your Windows user home directory. It typically is C:\Users\<YOUR_USER_NAME>.

You can be sure about that path by running echo $env:USERPROFILE in PowerShell.

Inside your Windows user home directory, create a new folder named .cloud-init (notice the . à la Linux configuration directories), and inside the new directory, create an empty file named Ubuntu-24.04.user-data. That file name must match the name of the distro instance that will be created in the next step.

Open that file with your text editor of choice (notepad.exe is just fine) and paste in the following contents:

`#cloud-config`
`locale: pt_BR`
`users:`
`- name: coleganet`
  `gecos: coleganet d`
  `groups: [adm,dialout,cdrom,floppy,sudo,audio,dip,video,plugdev,netdev]`
  `sudo: ALL=(ALL) NOPASSWD:ALL`
  `shell: /bin/bash`

`write_files:`
`- path: /etc/wsl.conf`
  `append: true`
  `content: |`
    `[user]`
    `default=coleganet`

`packages: [ginac-tools, octave]`

`runcmd:`
   `- sudo git clone https://github.com/Microsoft/vcpkg.git /opt/vcpkg`
   `- sudo apt-get install zip curl -y`
   `- /opt/vcpkg/bootstrap-vcpkg.sh`

Save it and close it.

That example will create a user named jdoe and set it as default via /etc/wsl.conf, install the packages ginac-tools and octave and install vcpkg from the git repository, since there is no deb or snap of that application (hence the reason for being included in this tutorial - it requires an unusual setup).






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

### Automatic setup with cloud-init





sudo su
apt-get update  
apt-get upgrade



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



