What is it?
-----------
A Task Window is a specific arrangement of tools and information designed to make it easy to perform a particular task. Task Windows can either be a single window or can be split into multiple sub-windows.

[![Animation showing changing task windows](Pages/Task-Window/task_window_change.gif)](Pages/Task-Window/task_window_change.gif)

By default, you can select Task Windows from a row of Task Window titles list at the top of the AAA main window. 

[![Task Window list](Pages/Task-Window/task_window_list.gif)](Pages/Task-Window/task_window_list.gif)

If you can't find the row of Task Window titles, it might not be present on the current Task Window! To add one, open the [Task Window designer](#design-your-own-task-window) and right-click the menu bar, then select `Show Setups`, or if a menu bar is also absent you can create one (New Bar -> Menu).

What can it do?
---------------
Task Windows contain tools and information displays for observing and interacting with recordings and creating your own recordings. AAA consists of a suite of individual tools and displays which can be arranged into one or more sub-windows and moved, scaled and otherwise customised according to your preferences. The arrangement of tools and displays within a Task Window does not affect their functionality: each element visible can be interacted with individually. 

To keep your workspace uncluttered and help recording subjects see information intended for them, most Task Windows provided with AAA only include a small subset of the available tools and displays. You can find other tools and displays on other Task Windows, or you can add anything you need into a Task Window of your own.

When AAA starts the default **Task Window** is ![image](https://github.com/user-attachments/assets/a599a34a-94f1-4aaa-ac8f-772f2bb88843) suitable for recording speech audio and ultrasonic (Telemed Micro or EchoB) data. Other task windows are configured for recording different combinations of data and for analysis of different kinds.

![image](https://github.com/user-attachments/assets/0160f6bd-5a50-41ae-bd57-789e7b4aadc0)

***
### Adjust an existing Task window
Task windows consist of subwindows. For example, the **Record Ultrasonic** task window is made up of the following:

***
**Menubar**: Main menu bar and task bar

![image](https://github.com/user-attachments/assets/7745ad94-a1c9-420f-ae7b-6dca6e45076e)

***
**Prompt Display**

![image](https://github.com/user-attachments/assets/67c0c02f-1f5c-43ac-a0ed-1e43bcc55a6b)

***
**Waveform Chart**

![image](https://github.com/user-attachments/assets/215c1fc3-7c04-4492-b4b4-75e3c5fa707e)

***
**Ultrasonic Chart**

![image](https://github.com/user-attachments/assets/6d145d31-7901-41cb-b5f4-5060547e1ca7)

***
**Prompts/recordings selection window**

![image](https://github.com/user-attachments/assets/a042aa8e-656d-4450-b22d-ebc6fba1401c)

***
**Ultrasonic display**

![image](https://github.com/user-attachments/assets/84dea41a-ea89-4f1a-b338-c98bfd3b49e1)

***
**Menu Bar** / Button Bar

![image](https://github.com/user-attachments/assets/39b69a16-951f-4f72-b231-06ad1ca66d9d)

***
**Status Bar**

![image](https://github.com/user-attachments/assets/dc4f153b-f539-4416-83c2-105b82376bf3)

***
The size of each subwindow can be adjusted by clicking and dragging on the boundary between subwindows. Any adjustments are not saved unless performed in Design mode (see below). The next time the design window is opened it will revert to the designed layout.

***
### Design your own Task window
Designing a new task window or permanently adjusting subwindow sizes in an existing task window is done in design mode. Because this is an advanced function access to this function is concealed as a ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right-click menu option in the application caption bar.

<details><summary><img src=
"https://github.com/user-attachments/assets/99c608cc-a04c-40ba-a499-0dc5745daad6"
></summary><sup>
A task window intended to record ultrasonic data must have an Ultrasonic Chart. A task window intended to record video must have a Video Chart.
</sup></details>

***
### Entering and Exiting Design Mode
In order to enter **design mode** click on the caption bar at the top of the AAA application with the ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right mouse button. Then select the ‘**Design**…’ option in the popup menu.

![image](https://github.com/user-attachments/assets/43927901-1903-4cdb-9d9e-5cd73d66e538)

<details><summary><img src=
"https://github.com/user-attachments/assets/25b253fb-ae54-4087-9daa-3bb08eb5b02f"
></summary><sup>
If there is more than one window with a caption bar (e.g. The ‘2-screen Ultrasound + Video’ Task Window) then only the Caption bar with Articulate Assistant Advanced - written in it has the ‘Design’ option.
</sup></details>

The ‘Design Dialogue’ list will then appear.

![image](https://github.com/user-attachments/assets/d2a887d5-e233-4205-b606-be62128536f6)

To exit design mode without saving any changes simply close the ‘Design Dialogue by clicking on the ![image](https://github.com/user-attachments/assets/4d059b09-91c9-403c-bc79-3da402b1e5ef). 

***
### Save Design Change and position Task Window button
Saving changes must be done before exiting design mode. To save changes made in design mode, click the ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right mouse button anywhere in the Task Bar to reveal the popup menu.

![image](https://github.com/user-attachments/assets/8df48894-8f2d-4376-a60d-937e8904a8ac)

Click ‘**Save** “<**Task name**>”’ (‘Save “Record Ultrasonic”‘ in this example). Saving always applies to the currently selected task window regardless of where you ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right-click.

Click ‘**Save as New Setup**’ to copy the current Task Window configuration to a new task window and leave the current task window unchanged.  You will be prompted to give this new Task Window a name. 

![image](https://github.com/user-attachments/assets/fdc2c7be-3087-44c1-a89e-d097e2acc83c)

The new task window button will appear at the far right of the Task bar. 

* Click ‘**Move** “<**Task name**>” **left**’ to shift the button position left in the bar.

* Click ‘**Move** “<**Task name**>” **right**’ to shift the button position right in the bar.

<details><summary><img src=
"https://github.com/user-attachments/assets/f1eaf9ac-2353-4c91-b91e-d27bb466a155"
></summary><sup>
When you start up AAA it will always display the leftmost Task Window.
</sup></details>

***
### Delete a Task Window
To delete a Task Window, first left-click to select the Task Window to be deleted. Then ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right-click to bring up the menu.
Click ‘**Delete** “<**task window**>” ‘  (e.g. ‘Delete EPG “Feedback” ’).

***
### Subwindows - Charts, Panels, Bars and Displays
Task windows are made up of subwindows that dock together and can be resized and positioned to create an ensemble suited to a particular task. Modules fall into 4 categories as follows:

**Charts**: Any subwindow which has a display with a time axis.

![image](https://github.com/user-attachments/assets/ff214a3b-73b7-427c-bdb4-48abbd1bd48b)

**Panels**: Subwindows that do not fall into the other 3 categories.

![image](https://github.com/user-attachments/assets/8d318d4b-88e6-4edb-b489-6f9c473e0d61)

**Bars**: Subwindows that cannot be resized in normal operation.

![image](https://github.com/user-attachments/assets/6a4cdbfb-056a-4aca-8ef2-f97ccef72f5c)

**Displays**: Any module with a graphical display, which doesn’t have a time axis.

![image](https://github.com/user-attachments/assets/561c01cb-e2ec-44d1-979a-be405954e2f2)

To create a new module, simply select it from the menu in the ‘Design Dialogue’.

The ‘Menu Bar’ can be configured further by right clicking in it to bring up the popup dialogue. The top three options in this popup menu control the visibility of ‘Menu’, Task ‘Setup Buttons’ and ‘Buttons’. There is a submenu allowing each of the buttons to be enabled or disabled.

![image](https://github.com/user-attachments/assets/090d4018-e75a-45a9-83c8-bd2b2d866bae)

The ‘Palate Display’ also has a popup dialogue to control the visibility of elements of the display . The elements consist of:
* Key. Colour scale
* Score. Variability Index
* Cumulative. Cumulative contact check box
* Comparison. Palate comparison gauge

![image](https://github.com/user-attachments/assets/dd9d620b-96b4-43d6-a9d2-4d0a74b1f131)

It is also possible to specify whether the ‘Palate Display’ is a ‘**Reference Palate Display**’. 

Note: Only one ‘Reference Palate Display’ permitted per ‘Task Window’.

***
### Repositioning a module in a Task Window
To rearrange the modules in a Task Window, click and drag the ![image](https://github.com/user-attachments/assets/c823edee-bdff-4628-89fa-e3364644b08e) in the top left corner of the window (or the ![image](https://github.com/user-attachments/assets/327dadea-58ad-48f3-8249-d6b5a42b4b3d) at the left edge in the case of ‘Bar’ type modules).

![image](https://github.com/user-attachments/assets/8105ebf1-fb7a-4dbe-bbf8-76ef37a078d6)

A grey outline that will move about the screen and ‘dock’ in positions relative to other modules. When you are happy with the position release the mouse button. The relative size of the module can be adjusted [as described above](#Adjust-an-existing-Task-window). 

![image](https://github.com/user-attachments/assets/be6b3047-f068-403c-89eb-428d26ce7010)

It is also possible to move a module so that it exists in a separate window on its own. In fact this is the state of a new module created by selecting a menu option from the ‘Design Dialogue’. To get a module to be separate from the main window, click and drag until the grey outline is not aligned with the other modules (as shown above) then release the mouse button.

Repositioning modules is an art that improves with practice.

***
### Deleting a Module from a Task Window
To delete a module from a Task Window move the module so that it exists in a separate window on its own (as described in the previous section) then close that window by clicking on the ![image](https://github.com/user-attachments/assets/c9ee0f87-342a-4f4c-acdd-d3032eb4b02f). 

How can I find Task Windows?
----------------------------
Several Task Windows are provided by default with a new installation of AAA, which you can select from a row of Task Window titles at the top of the AAA main window. You can freely edit these, create new ones, and move individual Task Window setups around as files on your computer. For info on how to edit and create Task Windows, [please read the section above about the Task Window designer](#design-your-own-task-window).

***
