##### (In the [[Task Window Designer|🧱-Window-Designer]] this is called "Prompts")


What is it?
-----------
**A prompt is a line of text, an image or a sample of recorded audio which is shown to the client when a recording begins**.

In AAA, every recording you make must be associated with a prompt, which is text, audio or video stimulus that you can optionally show to a participant to inform them what to say or do. You can also use prompts names/identifiers for your own use in your data recording, eg. _"Cough x3, Sitting Upright"_.
You must create at least one prompt to be able to record data.

Every prompt for the client is shown in the list with a row of checkboxes to the left of each one: A cross in a checkbox means that a recording is present there. For example, in the image below 4 recordings have been made for the prompt _"Lorem ipsum"_.

[![Image showing the prompt list](Pages/Prompts/promptList_Example_Small.png)](Pages/Prompts/promptList_Example.png)


What can it do?
---------------
To the left of a prompt you can click on any checkbox marked with a cross ([![X](Pages/Prompts/Checkbox_filled.png)](Pages/Prompts/Checkbox_filled.png)) to load that corresponding recording for that prompt to view or edit it. An empty checkbox ([![_](Pages/Prompts/Checkbox_empty.png)](Pages/Prompts/Checkbox_empty.png)) indicates no recording exists, and you can click on it _(or the prompt text)_ to create a new recording.

> _(To start recording, click the [![record](Pages/Basics-of-Recording-and-Analysis/record_button.png)](Pages/Basics-of-Recording-and-Analysis/record_button.png) button!)_

If the prompt list is an empty rectangle, it is either because the recordings or prompts are hidden, or because no recordings exist for this client and no prompts exist.

To add recordings to a prompt list, just right-click anywhere on it and choose `Edit Prompt List...`

[![Animation showing how to create a new prompt list, create prompts in it, import an image and record audio.](Pages/Prompts/PromptListExample.gif)](Pages/Prompts/PromptListExample.gif)

You can create a new prompt list from the menu at the top: `List`→`New`.

You can click on a prompt list from the column on the left to select it and edit it. The selected list will then be the only visible prompt list when you click `OK` to exit _(and any recordings you have already made on any prompt list will always be visible by default)_.

You can add an image, video or audio recording to any prompt, which will then be visible to the participant when you make a recording. You can do this in any prompt list by clicking on a prompt in the middle column and then using the menu at the top to import or record media.

<details><summary><img src=
"https://github.com/user-attachments/assets/73e97449-9b57-4932-b988-8663928271e9"
></summary><sup>
Optionally, you can add a number in square brackets at the end of the prompt. AAA will stop the recording automatically after this number of seconds. e.g. The following prompt will stop recording after 3 seconds. I always seem to follow my instincts rather than reason. [3] The [3] overrides a default duration for stopping recording which is set in Options|Settings|Utterances.
</sup></details>

### [Read more about the Prompt List here.](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B1-The-Prompt-List)

How can I find it?
------------------
- Every [[Task Window|🧱-Task-Windows]] in AAA has a prompt list on it somewhere by default, and it will always look the same.
- If you want to create a prompt or recording, right-click anywhere in the prompt list and select `Edit Prompt List...`.
- If you expect recordings or prompts to exist but you can't see them, they might not be visible. Right-click anywhere inside the prompt list and select each in turn of `Show Prompt list`, `Show Recordings` and `Show Both`. If none of them reveal any prompts or recordings, then no prompts or recordings exist for this client.
[![](Pages/Prompts/PromptList_ViewModes.gif)](Pages/Prompts/PromptList_ViewModes.gif)
