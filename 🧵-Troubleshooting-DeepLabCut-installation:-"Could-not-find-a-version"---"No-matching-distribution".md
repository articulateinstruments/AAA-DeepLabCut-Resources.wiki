### Does your error look similar to this?

<details><summary><img src=
"https://github.com/user-attachments/assets/a6c607da-1c8e-441e-8d2c-e09f6feffea2"
></summary><sup>
Pip subprocess error:
<br>ERROR: Ignored the following versions that require a different python version: 0.0 Requires-Python >=3.5, <3.8; 0.0.1 Requires-Python >=3.5, <3.8; 0.0.2 Requires-Python >=3.5, <3.8; 0.0.3 Requires-Python >=3.5, <3.8; 1.0 Requires-Python >=3.5, <3.8; 1.0.1 Requires-Python >=3.5, <3.8; 1.0.2 Requires-Python >=3.7.1,<3.11; 1.0.3 Requires-Python >=3.7.1,<3.11; 1.0.4 Requires-Python >=3.7.1,<3.11
<br>ERROR: Could not find a version that satisfies the requirement deeplabcut-live<=1.0.4,>=1.0.2 (from versions: 0.0b0)
<br>ERROR: No matching distribution found for deeplabcut-live<=1.0.4,>=1.0.2
<br>failed
<br>CondaEnvException: Pip failed
</sup></details>


**If you get this error then it is probably because you already had Anaconda or Miniconda installed on your computer before you installed AAA**. For an unknown reason, this causes a newly installed instance of Miniconda to be unable to download DeepLabCut.

We are still investigating the reason why this causes a problem. Unfortunately, **the only solution which we are aware of at present is to completely uninstall all instances of Anaconda and Miniconda from your computer** and remove all files left behind by them after uninstall, then reinstall them in a specific order. 

**Anaconda/Miniconda also contains a highly disruptive bug which occurs when you uninstall it**: the bug causes your computer to be unable to run `.bat` files anywhere on your computer indefinitely afterwards, which causes many unrelated Windows programs to malfunction. **However, this is easy to fix**. Because of this, to avoid confusion **please read through this page fully before uninstalling Anaconda or Miniconda**.

**This tutorial will require administrator privileges to complete**. If you don't have admin privileges, please speak to whoever manages your computer and show them this tutorial.




## Step 1: Back up your Anaconda and Miniconda environments
The process which you will follow later will require you to complete remove all traces of Anaconda and Miniconda from your computer, which will permanently delete all conda environments you have on this computer. 

**You should back up your conda environments now**.

To do so, please follow the official instructions here:
* If you were using **Anaconda**: https://docs.anaconda.com/navigator/tutorials/manage-environments/
* If you were using **Miniconda**: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html




## Step 2: Uninstall Anaconda/Miniconda

Please uninstall all instances of Anaconda and Miniconda on your computer using the official Miniconda/Anaconda uninstaller. 

You can find it by using your Windows Start menu to search for `Add Remove Programs`. 

Then search the list of _Apps & Features_ using the search box for `conda` to find the Anaconda/Miniconda uninstaller(s).




## Step 3: Remove all Anaconda/Miniconda files that were left behind after uninstallation

Please find any Miniconda directories which have been left behind on your hard drive and delete them. You might find such folders in the following places:
* **C:\Users\\**_your username_**\\.conda\\**
* **C:\Users\\**_your username_**\\Miniconda3\\**
* **C:\ProgramData\Miniconda3\\**

Removing these folders should be sufficient, but if you wish to search your whole computer's storage then search for the substring "conda" in filepaths.




## Step 4: Clean conda from the _Windows Registry_

**Use your _Windows_ Start menu to open the Registry Editor**, which you can find by typing `RegEdit` into the Start menu. 
<br>![image](https://github.com/user-attachments/assets/7b539dad-d18b-4aed-94e9-111b9ef33f41)

Use the navigation bar at the top to go to

`Computer\HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\`

![image](https://github.com/user-attachments/assets/87946b31-b60c-49ea-a4c5-6e16ddd3a22d)

If in the navigation pane on the left you see a folder (aka. "_key_") called `Miniconda3` which is a child folder of `Uninstall` (possibly with trailing version information), please select that `Miniconda3` folder and **delete it**.

![image](https://github.com/user-attachments/assets/d95923c7-8552-44c5-9d73-542dd98e2ce0)

**After that, please restart your computer** (Miniconda uninstall seems to be quite messy and leaves lots of files lying around, some of which gets cleaned up on restart).




## Step 5: Fix the uninstall bug that breaks `.bat` files

Open Powershell (eg. by searching your Windows Start menu for `Powershell`).

Paste the following command into Powershell and run it:

`C:\Windows\System32\reg.exe DELETE "HKCU\Software\Microsoft\Command Processor" /v AutoRun /f`

This command modifies an item in your Windows Registry which has become corrupted by a bug in Anaconda's uninstall process. This will restore Windows' ability to run `.bat` files. If you want to read more about this solution to the bug, [click here](https://stackoverflow.com/questions/66335300/cmd-crashes-with-exit-code-1-after-uninstalling-anaconda).

**After that, please restart your computer** to ensure that startup scripts and Windows tasks are running correctly on your computer.

Please note that if you uninstall Anaconda or Miniconda again in the future, you will need to run this Powershell command again.




## Step 6: Reinstall AAA using our latest installer

You can get the latest AAA installer from our website: https://www.articulateinstruments.com/downloads/

You don't need to run the AAA installer with Administrator privileges but you can if you want. 

When choosing which components to install, **please ensure that the following are all selected**: 
* **`AAA Software`**
* **`'DeepLabCut' machine-learning tongue and lip tracking models`**
* **`Default user settings`**.

![PsqMx91QDbfMclOb](https://github.com/user-attachments/assets/13f18685-a237-491e-b34d-d7a50c12e26b)

This should then show you a Miniconda installer part way through installation. 

When presented with the option, please tell it to install for "**Just Me**".
<br>This installs Miniconda into your user folder, which helps ensure that AAA has access to it and isn't blocked by Windows.
<br>Leave all other options in the Miniconda installer at their suggested defaults, please, and proceed with the installation.

![Tj2ooTlM0KMh4ZA3](https://github.com/user-attachments/assets/57fc94dd-1d5a-4e26-9dd4-c8370692eb5c)
![UeOgk89PpRPJxjT0](https://github.com/user-attachments/assets/eb709520-6845-4c63-a9d0-3de95427baea)
![A0zQUAl74e8woo2q](https://github.com/user-attachments/assets/763d2142-1674-4a8d-81fe-061e22fe91ae)

After installation of Miniconda is done, the AAA installer should then install DeepLabCut automatically. 

If _DeepLabCut_ is successfully installed, you will see this message:
<br>![ziF0Xt03acGz7TJe](https://github.com/user-attachments/assets/083d5c08-2619-445e-bfe5-131579a8db04)

AAA automatically performs a test of DeepLabCut after installation to check that it's working correctly. The above message appears if the test succeeds.

If you want to independently verify that it's working, then run AAA and use DeepLabCut to fit a spline to the example data. You can [read a tutorial on how to do so by clicking here](🧵-How-to-automatically-fit-Splines-to-your-recordings).




## Step 7: Re-install the Anaconda/Miniconda you had before, and re-import your backed-up environments

If you are comfortable working with the command-line, and you want to keep things simple, you could re-import your backed-up environments into the version of Miniconda which was installed by AAA. This ensures only one instance of conda is installed on your computer, which might avoid future issues caused by multiple instances of conda conflicting, such as the error that brought you here.

If you want to install another instance of conda anyway, the latest versions of Anaconda and Miniconda can be downloaded from: https://www.anaconda.com/download/success

For re-importing your backed-up environments, please follow the official instructions here:
* If you were using **Anaconda**: https://docs.anaconda.com/navigator/tutorials/manage-environments/
* If you were using **Miniconda**: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html



## Step 8: Run AAA and verify that DeepLabCut still works after restoring your original work

This is to check that your installation of Anaconda/Miniconda and/or the restoration of your environments have not damaged DeepLabCut.

Please run AAA and use DeepLabCut to fit a spline to the example data. You can [read a tutorial on how to do so by clicking here](🧵-How-to-automatically-fit-Splines-to-your-recordings).

If it works correctly, you're done! Congratulations!



## Troubleshooting suggestions (for if you encounter problems during this tutorial)
* If the AAA installer automatically runs AAA and **AAA crashes part way through startup when you'd be expecting it to install DeepLabCut**, this is almost certainly caused by the bug in Anaconda that prevents `.bat` files running. Please **ensure you did the step in which you run the Powershell line of code, which is described in [Step 5](#Step-5-Fix-the-uninstall-bug-that-breaks-bat-files)**. After you've done it, please go through the AAA install process from the installer again.
* If the AAA installer just **silently never runs the Miniconda installer even with the DeepLabCut models component ticked in the installer**, please ensure you have done [Step 4](#Step-4-Clean-conda-from-the-Windows-Registry) to clean up Miniconda's uninstaller from the Windows Registry. Anaconda/Miniconda have a really messy uninstall process that leaves lots of stuff lying around, and making a fresh installation of Miniconda can go wrong if you don't manually clean up after it.

If you are still unable to resolve this, please [contact us](https://www.articulateinstruments.com/contact-us/) at Articulate Instruments and tell us as much as possible about the problems you are having. We will do our best to help you!