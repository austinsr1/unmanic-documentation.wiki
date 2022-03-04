**Unmanic Windows 10 Install guide**

# Installing WSL 2(Windows subsystem for Linux 2)
Verify you are running Windows 10, Version 1903, Build 18362 or higher.
You may check this by pressing windows key R.

In the run dialog, type: “winver” without the quotes and press enter. 
![](https://github.com/austinsr1/unmanic-documentation/blob/master/static/unmanic_windows_install_images/winver_run.PNG)
![](https://github.com/austinsr1/unmanic-documentation/blob/master/static/unmanic_windows_install_images/winver.PNG)

If you are not running Version 1903, Build 18362 or higher, you can download the Windows Update Assistant from Microsoft. https://www.microsoft.com/en-us/software-download/windows10 . 
This will update your system to the newest Windows 10 version.

As an administrator account, open a cmd window by pressing windows key R
![](https://github.com/austinsr1/unmanic-documentation/blob/master/static/unmanic_windows_install_images/cmd.PNG)

In the run dialog, enter the command, cmd and click ok.
Enter the following command in the cmd window: "wsl --install -d Ubuntu" without the quotes.
Once the command has finished, reboot your computer.
After rebooting, the Ubuntu install will continue. This will take a few minutes. Do not close the Ubuntu dialog box while it is installing.
![](https://github.com/austinsr1/unmanic-documentation/blob/master/static/unmanic_windows_install_images/post%20reboot%20ubuntu%20install.PNG)

You will eventually see a prompt to Enter new UNIX username: prompt. 
![](https://github.com/austinsr1/unmanic-documentation/blob/master/static/unmanic_windows_install_images/username.PNG)

Select a username and press enter. It will now prompt for a New password: . Enter a password and press enter. It will then ask you to Retype new password. Verify your password and press enter.
You will now be at a bash prompt. If at any point, you close the Ubuntu bash window, you can re-open it by pressing windows key R and typing: bash then press ok.
![](https://github.com/austinsr1/unmanic-documentation/blob/master/static/unmanic_windows_install_images/run%20bash.PNG)

#Mount your media library in WSL 2 Ubuntu

First, we will make a mount point for our library.

To make the changes we need to directories and files, we will use the sudo command. This will prompt for the password that you set earlier.

As an example, we will use the Windows drive letter Y for the location of our library.

In your Ubuntu bash window, type: "sudo mkdir /library" without the quotes. This will create a local mount point where Unmanic will be able to see your media.

Next, we will want to make sure this drive will be mounted after reboots. For this command, we will need to run as root. 

From the Ubuntu bash window, type: sudo su -  and press enter. Enter your password when prompted.

Next, we will add the drive entry to the fstab file.

With the following command, we will want to leave the quotes in place. Replace Y with the drive letter of your mounted library.

From your Ubuntu bash window, type: echo "Y: /library drvfs defaults 0 0"  >>/etc/fstab

Next, we will need to mount the drive. From the Ubuntu bash window, type: "mount -a" without the quotes.

To verify the drive is now mounted, type: "df -h" without quotes.

The drive will be shown somewhere in the listed  entries.
