## Superuser vs. Sudo User

A superuser on Linux (also commonly referred to as the root user) is a user with full administrative privileges. However, due to the power and potential dangers of having superuser privileges, it is generally recommended to perform most tasks as a regular user and only use the root user when strictly necessary.

By default, the root user account is usually disabled for security reasons. If you are logged in as a non-root user and you need to perform administrative tasks, you can use the "sudo" prefix to run the command with administrative privileges. If you are already logged in as the root user, you don't need to use the "sudo" prefix. Using the "sudo" prefix in this case will result in a "sudo: effective uid is not 0, is sudo installed setuid root?" error message.

Some distributions allow the initial user to use "sudo" commands, while others may not have the initial user set up with "sudo" privileges. You can check if the initial user has "sudo" privileges by attempting to run a "sudo" command and seeing if it succeeds. If the initial user doesn't have "sudo" privileges, they can be granted by another user with "sudo" privileges or by logging in as the "root" user.

It's recommended to create a non-root user with administrative privileges and use that user instead of the root user, as it's a best practice in terms of security. Logging in as the root user directly exposes the system to potential security risks and it's not considered safe. By creating a separate user, you can limit the impact of accidental mistakes or malicious actions.

A user with full administrative privileges, also known as a "sudo" user, has similar permissions as the "root" user. However, the term "superuser" is typically reserved for the "root" user, who has complete control over the system.

[#](https://askubuntu.com/a/874296) In Ubuntu the first user or owner of the system is automatically added to the sudo group and can act like as an sudo member. There two ways in which you can act or exercise sudo or root powers, these are:

### When you run a command that needs sudo privileges like say:

*   sudo apt update

here you will be asked for password which will be used to check if you belong to the sudo group like the root user, if so the command will run else it will not

### When you switch to the root user with the command:

*   used when root account has been unlocked and here root password will be needed

    1.  su -

        used when root account has not been unlocked you will be asked for your password to check if you belong to root group

    2.  sudo -i

Adding a new user to Ubuntu does not change that, and if you want that user to have root powers or sudo powers you will need to add the user to the sudo group with:

sudo usermod -G sudo -a user

[apt vs apt-get](https://itsfoss.com/apt-vs-apt-get-difference)