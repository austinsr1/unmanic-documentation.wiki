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


