**A prompt is a line of text, an image or a sample of recorded audio which is shown to the client when a recording begins**.

At minimum, a prompt consists of a line of text terminated in a carriage return linefeed. It may be a single word or a passage of text. 

![image](https://github.com/user-attachments/assets/c4c30a50-c628-460e-8f7b-3469037a21fc)


<details><summary><img src=
"https://github.com/user-attachments/assets/73e97449-9b57-4932-b988-8663928271e9"
></summary><sup>
Optionally, you can add a number in square brackets at the end of the prompt. AAA will stop the recording automatically after this number of seconds. e.g. The following prompt will stop recording after 3 seconds. I always seem to follow my instincts rather than reason. [3] The [3] overrides a default duration for stopping recording which is set in Options|Settings|Utterances.
</sup></details>

Since version 220, AAA has been able to read and display Unicode prompts. In previous versions it was necessary to use fonts or present pictures of prompt texts in languages unrepresented in the basic ASCII character set.

![image](https://github.com/user-attachments/assets/cb3bc475-24d6-4c47-a372-ce6e993e51bc)

***
### Create a List of Prompts
The list of prompts can be changed with the **Edit**|**Prompt List…** dialogue. 

![image](https://github.com/user-attachments/assets/ad1d8197-c25b-42d0-a8bf-ad03edd4f89a)

On startup, the AAA demo project has sample prompt lists default, AAA demonstration and MoCHA.

![image](https://github.com/user-attachments/assets/02deb27f-6f1f-4e68-9b8c-aef040fc419c)

When you create a new project you can choose whether to copy these lists into the new project. If you choose not to copy them, this will reduce the size of the project but you must then create your own list with at least one prompt. 

The easiest way to create a list is to **cut and paste** a set of prompts that you have prepared in word or excel or found on the internet into the **default** list. Each recording can be prompted by text, an image, an audio or a video clip.

<details><summary><img src=
"https://github.com/user-attachments/assets/0bb1d4f7-9a53-4d10-9c5d-05ecf339e76f"
></summary><sup>
If you already have a list of prompts in a text file, simply select and copy the list from the text file using <Ctrl>-C in your text editor and paste into the Prompt List Editor using <Ctrl>-V
</sup></details>

To create a new list click the List menu item ‘New’, which sets up a Title and opens a new blank list.

![image](https://github.com/user-attachments/assets/c15576f0-4a04-4087-9cde-a7178e0d7b72)
![image](https://github.com/user-attachments/assets/d8bfee7f-0bfc-486b-8b7d-fe34b473538f)

‘**Rename…**’  allows the currently selected list to be renamed.

‘**Delete**’ allows the currently selected list to be deleted. This may save space especially if the list has audio, video or image prompts.

‘**Convert old prompts to unicode**’ allows prompt lists which were stored in special fonts in previous version of AAA to be converted to unicode. (This is explained more if you continue reading this page.)

***
### Load and save prompt lists
Promptlists are stored within the database but they can be exported or imported in csv format. The benefit of this format over cut and paste is that it records associated bitmaps and audio. Exporting the default promptlist exports the associated bitmaps as well as the csv file.

![image](https://github.com/user-attachments/assets/252e82a5-1b2a-49a7-ae07-f560ed4878c6)

In the csv file
* Column 1 contains the prompt text
* Column 2 contains the name of any image bitmap
* Column 3 contains the name of any audio wav 
* _(Currently video .avi files are not saved – but will be in column 4 in future versions.)_

![image](https://github.com/user-attachments/assets/d7b6d638-67c4-4875-a450-d03c85d593e9)

Csv files will be shown in the bottom panels of the promptlist editor if they are present in the **Prompts folder** under the application folder.

![image](https://github.com/user-attachments/assets/138c953a-1fcc-4732-b101-114dbb41c7dd)

Click the ![image](https://github.com/user-attachments/assets/4364c45d-c3c7-4f71-b903-dc67cb75c7d9) button to import the prompts and associated images and audio into the current project.  An editor will appear. You can use the editor to change the name of the list and delete any media files you don not wish to import.

![image](https://github.com/user-attachments/assets/5613a79d-3d24-40db-9fe1-00ac34923c54)

***
### Edit the currently selected prompt list
To select an existing prompt for editing double-click or click on it and then click again.

![image](https://github.com/user-attachments/assets/882ab985-995e-4611-870f-efbd477aec5a)

To add a new prompt to the end of the list, click below the bottom entry or right-click ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) and select **add** from the menu.

![image](https://github.com/user-attachments/assets/a4e54ced-154f-48ea-99df-fdae4024e3ea)

<details><summary><img src=
"https://github.com/user-attachments/assets/61627b97-af7b-4291-a6d5-45b6b512dfad"
></summary><sup>
Lines can be multiselected using click and drag, Shift-Click or Ctrl-Click. Use cut Ctrl-X and paste Ctrl-V options to move groups of prompts to different positions.
</sup></details>

![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) Right-click for a menu of options.

![image](https://github.com/user-attachments/assets/2f3576e3-1c9c-48b3-99b9-8c5ac864b499)

* ‘Add’ – adds a new line to the bottom of the list
* ‘Delete’ – deletes the currently selected line or lines from the list
* ‘Move Up’ – moves the currently selected line up the list
* ‘Move Down’ – moves the currently selected line down the list
* ‘Copy’ – copies the selected lin or lines to the clipboard
* ‘Paste’ – pastes the conents of the clipboard above the currently selected line
* ‘Select All’ – select all lines
* ‘Duplicate’ – copies the selected line to the end of the list
* ‘Randomise’ – randomly re-orders the list

<details><summary><img src=
"https://github.com/user-attachments/assets/4e619d97-7353-42a9-a55b-facefaa25c7c"
></summary><sup>
To randomise 5 reps of a list: Ctrl-A to select all prompts, then Ctrl-V five times to duplicate the prompts. Then right-click and select randomise.
</sup></details>

***
### Picture Prompts
An image can be associated with each prompt. First create the image using your favourite program (e.g. Paint, Boardmaker, Adobe Photoshop etc.). This can be a drawing or a photograph. Copy the image to the clipboard from within that program. Then, from the Prompt List Editor menu, select ‘**Paste**’.

![image](https://github.com/user-attachments/assets/5bfa3b96-60b2-4b98-8cdb-7b4a03751896)

Select ‘**load**...’  to browse for an image file. Only *.bmp files are currently accepted. It brings up a dialogue where the file can be selected and previewed.

![image](https://github.com/user-attachments/assets/a098a414-0014-44f8-b8e2-847c8d4f9440)

Select ‘**Copy**’ to copy the image from the currently selected prompt. If the current prompt doesn’t have an image associated with it then this option will be disabled.

Select ‘**None**…’ to remove the image from the currently selected prompt. If the current prompt doesn’t have an image associated with it then this option will be disabled.

<details><summary><img src=
"https://github.com/user-attachments/assets/9341b2a0-eaf5-449f-8c57-66963e1734f7"
></summary><sup>
If you change a prompt that has an image or audio associated with it, the association will be lost (even if you make a simple change like adding a space or a comma). This is because the image is associated with the precise text. This also means that if the exact same text is placed in another Prompt List the picture will automatically be linked to it.
</sup></details>

***
### Audio Prompts 
A prerecorded utterance or sound can be associated with each prompt. To associate a wav file with a prompt simply click on the line in the prompt list that contains the prompt you want to link audio to then use the audio menu to:

![image](https://github.com/user-attachments/assets/ee0793c0-7f9d-423f-aee7-3a8868b08bbd)

‘**Load**’ – to browse for a prerecorded audio file.  It opens a dialogue. You can use any windows (wav) file as an audio prompt. 

![image](https://github.com/user-attachments/assets/6fec8246-8479-4b5e-a86e-fa32513c334a)

‘**Play**’ – to verify the audio associated with the selected prompt. Also can click ![image](https://github.com/user-attachments/assets/82214c07-509f-4ce9-bf74-6dab15778b20) button.

‘**None**…’ – remove the audio associated with prompt from the project.

‘**Record**’ – Record an audio prompt immediately using the microphone. You can also click the ![image](https://github.com/user-attachments/assets/5c020ac5-7b12-48a6-8924-8238de7a5045) button.

***
### Video Prompts 
Read the instructions above for Audio prompts. Video prompts must be prepared in separate video editing software and be in *.avi format. 

![image](https://github.com/user-attachments/assets/a25df397-0077-4497-aa95-baba1106cd28)
![image](https://github.com/user-attachments/assets/9ff4e64d-11a5-42c1-b396-14121d594cd4)

Select a prompt in the list and then use the ‘Video’ menu option to load the video and associate it with the recording.

<details><summary><img src=
"https://github.com/user-attachments/assets/9341b2a0-eaf5-449f-8c57-66963e1734f7"
></summary><sup>
If you change a prompt that has an image or audio associated with it, the association will be lost (even if you make a simple change like adding a space or a comma). This is because the image is associated with the precise text. This also means that if the exact same text is placed in another Prompt List the picture will automatically be linked to it.
</sup></details>

***
### Choose when to play audio or video 
Audio/video prompts default to playing before recording starts. Options are available in the Prompt Editor to start playing the audio or video prompt at the same instant that the audio recording starts. Alternatively, it can also be set to start with a delayed text/image prompt after the recording starts. 

![image](https://github.com/user-attachments/assets/217dbbd3-4b7a-4976-98d7-94afb90d748c)

***
### Delay presentation of text/image prompt
For studies of anticipatory articulation and reaction times AAA can delay presentation of prompts until some time after recording starts.

Select Options|Settings from the main menu. Select the Utterances tab and the delayed prompt subtab.

![image](https://github.com/user-attachments/assets/ef8ab4c7-4180-49e4-bf18-d0dc1620da08)

1. Specify the wait time after recording starts and before the prompt text/image is displayed.
2. During the waiting time choose to present some text e.g. “Ready…” and/or an image
3. At the instant the prompt appears, specify an audio file to play.  E.g. Play a beep.

If these options are blank they will be ignored.

***
### The prompt window
The prompt will appear in the prompt window.


