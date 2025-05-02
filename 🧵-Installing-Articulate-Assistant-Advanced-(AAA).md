***
1. **Get the AAA installer**. You can get it from 2 places:

   **a**. Download the latest version of AAA from http://www.articulateinstruments.com/downloads/ 

   **b**. Insert the USB drive we sent you with your hardware and open it in Windows.



      ![image](https://github.com/user-attachments/assets/eccbd471-332c-4f2b-8e45-721fc1731cba)
      > **Left**: AAA Licence Key, **Right**: Installation USB drive


***
2. **Run the AAA installer** by right-clicking it, choosing "_Run as Administrator_", and follow the instructions it shows you.

   ![image](https://github.com/user-attachments/assets/ca8751e5-4510-4af0-8d6a-db8578b6835f)

   [You need Windows administrator privileges](https://support.microsoft.com/search/results?query=administrator+privileges&isEnrichedQuery=true); you may need to ask for help from your IT services if it’s not your own computer.




   <details>
     <summary><h4>Click here if you need more help with the installer.</h4></summary>

     #### Read the license agreement. If you agree to it, click "I accept the agreement", and then click "Next".
     ![image](https://github.com/user-attachments/assets/781d434b-d714-466a-a3fd-40454795d639)

     #### Choose the location on your computer that you want to install AAA. 
     Please choose a location that is inside your User folder, for example in your "Documents" folder. 

     _(This is because AAA always needs permission to write and edit files inside its own folder at runtime.)_

     You can use the "Browse" button to choose a location on your computer.

     ![Image](https://github.com/user-attachments/assets/19952a15-62bd-452f-a2e3-3af114f63c9b)

     Once you have chosen a location, click "OK" to close the browse pop-up window, then please click "Next".

     If you already have AAA installed then you can either choose to install this version of AAA to a new folder, or overwrite a previous installation of AAA by selecting its folder again as the folder you wish to install to.

     #### Choose what features you would like to install. 

     If this is your first time installing AAA then you **MUST** choose "**Full install of AAA**", or tick every box by clicking on each one so it has a tick shown in it.

     ![image](https://github.com/user-attachments/assets/2ace72c3-99d2-4146-82ce-d74f0922403b)

     The exception to this is if you already have Anaconda installed on this computer. AAA can use an existing installation of Anaconda. _(However, if you later encounter problems with Anaconda or DeepLabCut, try redoing this entire installation process, but install Miniconda in addition to Anaconda.)_

     After you have done this, please click "Next".

     If you have already installed AAA at least once before on this computer, you can choose whatever features you want by using the drop-down list or ticking/unticking the boxes. 

     #### Choose if you would like a shortcut to AAA to be placed on your desktop.

     This will overwrite any shortcut called "AAA" that is already on your desktop! 

     ![image](https://github.com/user-attachments/assets/f6776b0b-8af8-4d68-be85-6361490a6d17)

     After you have chosen, please click "Next".
     
     #### Your choices are now shown. Please check them to ensure they are correct. If they are correct, click "Install".
     If you wish to modify any of your choices, you can either click the "Back" button or close the installer and begin again from the start.

     ![image](https://github.com/user-attachments/assets/62f42c9b-94f0-4b8d-bdef-4e3900d13995)

     #### If you see the following error message, it means that you chose to install AAA in a location which you don't have permission to modify.

     ![image](https://github.com/user-attachments/assets/59c2f478-a9cd-4696-9c13-62cf71876864)

     If this happens then please choose a different location, or **check that your antivirus isn't preventing it** and try again. 

     If the issue persists, please contact your IT services. If it's your own computer, check which usergroups have ownership of the folder. You might need to call the cmd/powershell commands "takeown" and/or "icacls" on the folder that you wish to write to.

     #### After the installation is finished, new pop-up windows might appear which guide you through the next stages of setup.

     You might see a message saying that Dinkey Dongle drivers have been installed. Click "OK".

     ![image](https://github.com/user-attachments/assets/5ae4e6cb-3e9f-413e-a3cf-148ab1fd80a3)

     <details open>
       <summary><h3> You might see an ImagingSource installer which asks you to connect devices.</h3></summary> 

     ![image](https://github.com/user-attachments/assets/aa9de4cd-bc30-4d56-b8f6-e8b00720a8ab)

     **If you purchased a lip video camera, please ensure its data connector (BNC) is correctly plugged into the ImagingSource box, the ImagingSource box is correctly plugged into your computer by USB, and ensure that your camera's power cable is plugged into the mains electrical power and switched on.** Then ensure all checkboxes are ticked and click "Next".

     **If you do not have a lip video camera, click** "**Cancel**".

     ![image](https://github.com/user-attachments/assets/f652fd60-2123-43c2-8d04-83e1a5c2734a)

     ![image](https://github.com/user-attachments/assets/eac9d6ee-321c-4c58-af88-6f7200958310)![image](https://github.com/user-attachments/assets/1f43c9d8-4bf0-49f0-8034-a7173cbb9679)

     After installation is complete, click "Finish".
     </details>

     <details open>
       <summary><h3> You might see a TELEMED Driver installer.</h3></summary>

     ![image](https://github.com/user-attachments/assets/1538e0f6-c656-4caa-b925-9ed4882b0fc1)

     Please ensure "Uninstall existing drivers" is **ticked**. Then, click "Next".

     ![image](https://github.com/user-attachments/assets/3ce9f046-3325-4d31-8444-52baf39d4795)

     Please ensure _all_ checkboxes are **ticked**. Then, click "Next".

     It will then show you the settings it will use. Click "Next".

     ![image](https://github.com/user-attachments/assets/b1215d66-ccb5-4f05-bdc1-700f1ab7d8fe)![image](https://github.com/user-attachments/assets/7a26f627-70e0-435e-a07a-6731973f4744)

     After installation is finished, ensure that "Scan for hardware changes" is **ticked** and then click "Finish".
     </details>
     
     <details open>
       <summary><h3> You might see an Echo Wave II installer.</h3></summary>

     ![image](https://github.com/user-attachments/assets/da8238c5-4744-42dc-9eea-228e8a8582d1)

     Click "Next".

     It will ask you if you want to overwrite all presets and settings.

     ![image](https://github.com/user-attachments/assets/edfb45e8-36a5-4766-a7d9-a78a1226e1a4)

     Click the button which says "**I agree to overwrite all presets and settings**". Then, click "Next".

     ![image](https://github.com/user-attachments/assets/d68c0bef-1f14-4e6f-9292-83291b209a85)

     Choose your region by clicking on the appropriate button _(This does not affect the functioning of the software)_. Then, click "Next".

     ![image](https://github.com/user-attachments/assets/23e03e93-c804-494b-8325-f1de442d1e0f)

     You are now presented with a choice of where to install the Echo Wave II software. You can either change it to a folder of your choice by clicking the "Change" button, or **leave it at the suggested default location**. Once you are satisfied that it is set to a location you want, click "Next".

     ![image](https://github.com/user-attachments/assets/d985e9e4-3359-4fbe-87c9-9c2900a9812b)

     Echo Wave II has multiple shortcuts that it wants to put in your Windows Start Menu. Here you can choose what folder in your start menu the shortcuts will be created in. You can **leave it at its suggested default location** and click "Next".

     ![image](https://github.com/user-attachments/assets/9fb8cb54-d7eb-4f22-a4b2-faeec0c41956)

     If you are happy to proceed with installation, click "Next".

     Installation may take some time. Once installation has finished, click "Finish".

     ![image](https://github.com/user-attachments/assets/a797bace-f0f3-4d66-afeb-5448dea71e55)
     </details>

     <details open>
       <summary><h3> You might see an x264vfw H.264/MPEG-4 AVC codec installer.</h3></summary>

     ![image](https://github.com/user-attachments/assets/02c1bb77-23af-4f73-92be-aba41933c01c)![image](https://github.com/user-attachments/assets/00d6a2e7-87e6-4c1e-b306-74c4e5eb4995)

     Please click "Next" and then read the license agreement. If you agree to it then click "I Agree".

     You will be given a choice of which features to install. 

     ![image](https://github.com/user-attachments/assets/ad7888b2-e249-458d-a2a0-03963868827d)

     Please ensure all components are **ticked** by clicking on any that are not ticked. Then, click "Next".

     ![image](https://github.com/user-attachments/assets/2fcc9733-67ae-4c9a-831e-df967ff12abf)

     You can now choose what location on your computer you would like these video codecs to be installed to. You can choose a location by clicking the "Browse" button, or you can **leave it at the suggested default location**. Once you have chosen a location, click "Install".

     ![image](https://github.com/user-attachments/assets/06193782-c792-4657-b89c-c8edf9d2607d)

     Once it has finished installing, it will wait at the screen with the progress bar. To proceed, you must **click the** "**Next**" **button**.

     ![image](https://github.com/user-attachments/assets/7742280c-2f72-4e1a-9889-8c9a327f4e0a)

     Click "Finish".
     </details>

     <details open>
       <summary><h3> You might see a Miniconda 3 installer.</h3></summary>

     ![image](https://github.com/user-attachments/assets/9631e43e-494f-4fbd-923e-f61b8350c634)![image](https://github.com/user-attachments/assets/da4f65f6-006c-4e5c-bb80-522184b615f8)

     Click "Next". Then, read the license agreement. If you agree to it, click "I Agree".

     ![image](https://github.com/user-attachments/assets/2e9d1994-c424-4ce4-a8e2-2bfe85b167fa)

     ### The choice of whether you install for "Just Me" or "All Users" is important!

     **If only one person will be using this computer for AAA, choose** "**Just Me**", even if you have administrator privileges. _(If IT services are doing this installation, they should please ensure that Miniconda is installed into the user folder for the person who will be using it.)_

     **If IT services are installing this on a machine which will serve multiple users of AAA on different user accounts, choose** "**All Users**" **but be aware that _every_ end user will need write and execute permissions to the Miniconda folder**.

     Once you have chosen, click "Next".

     ![image](https://github.com/user-attachments/assets/3ecf569b-7279-4749-be3e-64295de6b778)

     You can choose what location on your computer you would like to install Miniconda to. You can use the "Browse..." button to choose a location. However, **it is strongly recommended that you leave it on the suggested default location**.

     When you are ready to proceed, click "Next".

     ![image](https://github.com/user-attachments/assets/1f3a2415-8ee0-4da2-a1dc-7c7814c70bc2)

     **Please leave both options unticked** so that they are not selected. Then, click "Install".

     Once it has finished installing, it will wait at the screen with the progress bar. To proceed, you must **click the** "**Next**" **button**.

     ![image](https://github.com/user-attachments/assets/71f55482-ec5d-46c1-99ba-7d3b829c3b2b)

     ![image](https://github.com/user-attachments/assets/2a65604c-618b-4202-b8e4-ccf5c05df393)
     
     **Untick both options so they are not selected**, and then click "Finish".
     </details>

     <details open>
       <summary><h3> You might see a AAA splash screen or DeepLabCut progress bar appear.</h3></summary>

     <details>
       <summary>Please wait, as this might take up to 1 minute. If it takes more than 1 minute, please click here.</summary>

     **Look in your Windows Taskbar at the bottom of your screen for a command prompt window, then click on it to view it**.
    
     It might look something like the image below.
    
     ![image](https://github.com/user-attachments/assets/099e30f6-e590-4431-9199-1f660472c7c7)

     The text written in it will show what the installer has been doing. It is probably installing DeepLabCut, which is large software that can take several minutes to download. Once it is finished it will proceed automatically to the next stage of installation.

     If it has stopped and shows errors, please screenshot them or take a photograph of them and send them to us by email. We will help you!

     </details>
     </details>

   </details>

   When the final part of installation is complete, you will see an option to launch AAA. 

   **Untick** it so it is **not** selected, then click "Finish".

   ![image](https://github.com/user-attachments/assets/d0cb4109-575e-4d64-871a-92934ef0663c)




***
3. **Run Echo Wave II**:

   Open the _Windows_ Start Menu and search for "**Echo Wave II**", then right-click on it and **Run as Administrator**, or look in the "TELEMED" folder in the Start Menu.

   ![Image12](https://github.com/user-attachments/assets/e92576d6-caea-4506-bcc5-89db1d6a7725)

   Wait for Echo Wave II to start. You should see a live image from your ultrasound system.

   If you don't see an ultrasound image, please [check that your hardware is correctly set up](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-set-up-your-hardware-correctly). 

   If you still don't see an ultrasound image, please [email us](https://www.articulateinstruments.com/contact-us/) and we will help you.

   <details><summary><img src="https://github.com/user-attachments/assets/b99bf9ae-9ab8-430b-8218-8e3e1f975841" width=800></summary><sup>If you don’t run Echo Wave II before running AAA then you won’t see any ultrasound image in AAA!</sup></details>

***
4. **Close Echo Wave II**.

***
5. **Restart your computer**. This is an important step to finish installation of the drivers.

***
After your computer has restarted:

6. **Run AAA**:

   **a**. Double-click the shortcut on your _Windows_ desktop.

   ![Image](https://github.com/user-attachments/assets/15001520-c68f-4598-912f-a57aae5e3d45)

   **OR**

   **b**. Open the _Windows_ Start Menu and search for "**AAA**", then click on it, or look in the “ArticAsst” folder in the Start Menu.

***
7. _(Optional)_ **Insert your Dongle License USB Key into the computer** _(**after** you have installed AAA, not before)._ You must do this to allow you to record and edit your own data. If you do not have a License Key, you can only play with the demo data provided in AAA. 

   **You can buy a License Key by emailing us** at [purchasing@articulateinstruments.com](mailto:purchasing@articulateinstruments.com).

<details><summary><img src=
"https://github.com/user-attachments/assets/0c16c15a-4f88-4f31-9675-621485ee3342"
></summary><sup>
Your USB Licence Key is valuable! Don’t lose it! Keep it safe when you’re not using it!
</sup></details>

<details><summary><img src=
"https://github.com/user-attachments/assets/5cd93577-ee34-42b6-9b98-89038f684e8f"
></summary><sup>
If Windows asks you for drivers for a new device, this is likely because you put in the USB Licence Key before the installation was done. Just remove the USB Licence Key, then install AAA, then restart your computer.
</sup></details>

***
Once AAA is installed, the next step is to set up your ultrasound settings.
# Next: [How to set up your ultrasound settings...](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-change-your-ultrasound-settings)