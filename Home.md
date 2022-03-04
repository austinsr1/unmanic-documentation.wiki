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

**Mount your media library in WSL 2 Ubuntu**

