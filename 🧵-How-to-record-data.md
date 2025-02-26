Articulate Assistant Advanced™ starts up in a demonstration project containing data that can be analysed but it is not possible to record new data in this project. 

The ![image](https://github.com/user-attachments/assets/3a76a2ad-d19e-4ab0-9c1e-bc4492de39aa) button will be inactive.  

**To be able to record and activate the record button you must do four things**:
1. Either create a new project or open a project that you previously created.
2. Either copy prompts from the current directory or create your own Prompt List.
3. Create a Client/participant.
4. Make sure an audio recording device is enabled.

### Create a project, a prompt list, and a client
To create a new project select the “File” menu and select Create/Copy project…

![image](https://github.com/user-attachments/assets/c6504215-4a3e-4692-91dc-4c33d887733d)

![image](https://github.com/user-attachments/assets/1d3ec4b3-9cce-42d4-a0c5-22207d145de9)

1. By default the projects root directory is the directory from which the application is run. However, you may prefer to specify a separate location for data storage, perhaps in another folder or on another disk drive, dedicated to storing data.

2. ![image](https://github.com/user-attachments/assets/0b718e34-5e05-4935-94fd-e4e149728f95) to select the Project root or type or paste the path into the Projects Root edit box.

3. To remember this location the next time you create or open a project, click the ![image](https://github.com/user-attachments/assets/d6cc2706-34e8-4fd7-9ea4-4fc5765ada77) button.

4. After setting the Project root, complete the ‘Project Name’ using alphanumeric characters. This will also be the name of the folder in which all the project data is stored. You may also specify the author and any details describing the project. 

5. Click ![image](https://github.com/user-attachments/assets/6ba821b4-12f8-42d0-a194-74b0ea24a7bb). You will be asked if you want to copy the Prompt List from the current project. It is easiest to click OK the first time you create a project. The prompts from the demo project will be copied to your new project. 

![image](https://github.com/user-attachments/assets/6192420e-fb14-4113-ad21-f2c8f74eb4df)

6. However, if you prefer not to add unwanted prompts to your new project and prefer to create your own Prompt List, click No. Then click Yes when asked if you want to open the Prompt List editor.  

<details><summary><img src=
"https://github.com/user-attachments/assets/0b793504-9fae-4ded-9e3b-7bf354368745" width=800
></summary><sup>
You must have at least one prompt to be able to make a recording.
</sup></details>

![image](https://github.com/user-attachments/assets/69a04fa8-d91b-4d90-8666-d871e624b6d8)

7. To quickly create a promptlist either type or paste text into the top right panel corresponding to the default Prompt List, click ![image](https://github.com/user-attachments/assets/1a68db25-487c-4c9a-b956-4cc656266359) and then ![image](https://github.com/user-attachments/assets/902490c4-ec90-40bc-b8cc-9eac3fefd715) when prompted to save. See following section for more advanced Prompt List options.

![image](https://github.com/user-attachments/assets/cbee1571-e686-482a-9d83-0abcbf551ed6)

![image](https://github.com/user-attachments/assets/ac1e18a8-6f2d-437a-8439-a4647e67f39d)

8. After importing or creating a promptlist you will be prompted to create the name of the initial client in this project. As a minimum you must enter text in the “family Name” box or the Ref box. Other information is optional.

![image](https://github.com/user-attachments/assets/bd391495-fc4a-4412-913e-cff4d89204b3)

### Select audio recording and playback devices
9. **You must have a soundcard enabled** to enable recording. Every AAA recording must have an audio data stream as it provides the time base for all the other data streams. If you are recording from a laptop you will have a choice of the built-in soundcard and microphone and the external soundcard (e.g. Focusrite Scarlett Solo). Usually the external soundcard will be selected by Windows automatically but it is good practice to confirm that the recording and playback is set to the external soundcard if you are intending to record  with it. 

<details><summary><img src=
"https://github.com/user-attachments/assets/f03ea702-d0d8-4a1d-a1fa-8cd0baeba97a"
width=800></summary><sup>
If you are using the external soundcard to record you MUST use the external soundcard to playback otherwise ultrasonic data will not synchronise correctly. If the laptop is used to playback then the system will temporarily halt recording while it swaps soundcard to playback. This results in critical loss of initial ultrasonic pulses which results in mis-assignment of ultrasound images relative to the audio.
</sup></details>

### Start and stop recording
To start a recording, select a prompt text by clicking on an empty box or the prompt text in the list bottom left. The ![image](https://github.com/user-attachments/assets/f05017e2-be27-4871-b328-98f02af6ec5e) button should now be active. Click ![image](https://github.com/user-attachments/assets/f05017e2-be27-4871-b328-98f02af6ec5e) to start recording. You will hear a beep and the prompt screen will turn green. When the speaker has finished speaking you can click the ![image](https://github.com/user-attachments/assets/20f48d1b-58f9-4380-b0be-0d5d54b33c80) button to stop the recording before the default duration.

![image](https://github.com/user-attachments/assets/2a13af54-ccdc-49de-816e-62b893ed0394)


11. The settings dialogue defines the **Maximum Duration** of the recording which defaults to 6 seconds. i.e After 6 seconds the recording will automatically stop and save. If you need to record for longer you can change this timer.

<details><summary><img src="https://github.com/user-attachments/assets/918f1e54-1d52-4bf1-a701-3485588ab7d7" width=800></summary><sup>You can set the maximum duration of individual prompts by adding a special suffix to the prompt. Just add a space and then the time in seconds in square brackets after the prompt. For example, the prompt "Hello world." could be set to a 3 second limit by changing it to "Hello world. [3]". This takes priority over the maximum duration set in the AAA options.</sup></details>

![image](https://github.com/user-attachments/assets/077a11d5-2f82-486d-8b59-6021eed7e22b)

![image](https://github.com/user-attachments/assets/d9425c25-c99a-49a3-ad6c-6cadb14c300e)

In the Settings dialog, **Maximum Attempts** defines the maximum number of recordings that can be made for a single prompt for a client across all sessions. It defaults to 256. i.e. more than 4 hours of 6 second recordings.

**Play WAV file** defaults to playing a BEEP at the start of the recording. This is a useful indicator for the participant to start speaking. **It is recommended to use the default BEEP.wav as this file is optimised for triggering the SyncBrightUp unit used for synchronising video**. 

***
Wondering what to do next? You can read our friendly guide about how to synchronise your data, measure the movement of anatomy, do data analysis, export your data and present your findings.
# Next: [Friendly guide to your first research project in AAA](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-Basics-of-Recording%2C-Analysis-and-Data-Export#welcome-to-articulate-assistant-advanced-aaa)