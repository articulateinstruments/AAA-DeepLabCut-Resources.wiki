What is it?
-----------
The Window Designer, also known as the "Designer" or "Task Window editor" is a tool that allows you to edit, create, duplicate, delete and rename [[task-windows|🧱-Task-Windows]].

What can it do?
---------------
When you open the designer AAA changes into design mode, in which you can manipulate the tools and displays that comprise a task window. Each element has a small square symbol in the top-left corner which you can click-and-drag to move it to a new position or pop it out from the window into its own sub-window. You can add new tools and displays from the designer drop-down menu. You can remove an element by double-clicking its top-left square or click-dragging it out into its own window, then closing the window.

[![Animation showing elements being moved and inserted](Pages/Designer/designer_pop_move.gif)](Pages/Designer/designer_pop_move.gif)

Once you have made changes to a task-window, you can right-click it in the list of task-windows to save it or save your changes as a new task-window (which does **not** overwrite the old one), rename it or delete it. Some elements have additional properties you can edit by right-clicking on them, such as menu bars which can be customised to become play/record buttons if you wish.

[![Animation showing context menu with various options](Pages/Designer/designer_menu_context.gif)](Pages/Designer/designer_menu_context.gif)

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

A grey outline that will move about the screen and ‘dock’ in positions relative to other modules. When you are happy with the position release the mouse button. The relative size of the module can be adjusted by moving your mouse over an edge/border of the module until the mouse cursor changes into a double-ended arrow similar to this `⤡`, then click and drag the mouse to move that edge/border. 

![image](https://github.com/user-attachments/assets/be6b3047-f068-403c-89eb-428d26ce7010)

It is also possible to move a module so that it exists in a separate window on its own. In fact this is the state of a new module created by selecting a menu option from the ‘Design Dialogue’. To get a module to be separate from the main window, click and drag until the grey outline is not aligned with the other modules (as shown above) then release the mouse button.

Repositioning modules is an art that improves with practice.

***
### Deleting a Module from a Task Window
To delete a module from a Task Window move the module so that it exists in a separate window on its own (as described in the previous section) then close that window by clicking on the ![image](https://github.com/user-attachments/assets/c9ee0f87-342a-4f4c-acdd-d3032eb4b02f). 


How can I find the Design window?
------------------
Right-click on the title bar next to the octopus logo, and select `Design`.

[![Animation showing how to open the designer](Pages/Designer/designer_open_1x3.gif)](Pages/Designer/designer_open_1x3.gif)

-----------------
<details><summary><img src=
"https://github.com/user-attachments/assets/03dbc146-e92a-4b84-a394-b38c04f291c8"
></summary><sup>
Each task window is stored on your computer as a _.esu_ file in the same directory as the AAA executable. These files can be individually copied to back them up or sent by email, etc. AAA scans for the presence of _.esu_ files when it starts up, but does not scan again until the next program startup. 
</sup></details>