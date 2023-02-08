1.  Log in to the server using [PuTTY](insert-link).

2.  Create a Linux User

When you first log in to a clean Linux machine, you are logged in as a regular user, which is created during the installation process. This user may have limited privileges and may need to use the "sudo" command to perform tasks that require administrative privileges.

[#](https://askubuntu.com/a/874296) In Ubuntu the first user or owner of the system is automatically added to the sudo group and can act like as an sudo member.

It's recommended to create a non-root user with sudo privileges and use that user instead of the root user, as it's a best practice in terms of security since it directly exposes the system to potential security risks. By creating a separate user, you can limit the impact of accidental mistakes or malicious actions.

To create a "sudo" user:

`sudo adduser <username>`

`sudo passwd <username>`

`sudo usermod -aG sudo <username>`

Then, run the following commands:

`sudo apt update`

`sudo apt update`

[#](https://itsfoss.com/apt-update-vs-upgrade) **apt update:** updates the package cache (to know which package versions can be installed or upgraded).
[#](https://itsfoss.com/apt-update-vs-upgrade) **apt upgrade:** upgrades packages to the new version.

3.  [Linode](insert-link)

Go to [Linode docs](https://www.linode.com/docs/guides/how-to-install-a-lamp-stack-on-ubuntu-20-04) and choose the Linux distro version being used.

You can find what Linux distro version and release the server is running with the following command:
`lsb_release -a`

[Then follow the given instructions.](https://www.linode.com/docs/guides/how-to-install-a-lamp-stack-on-ubuntu-20-04/#install-packages-separately)