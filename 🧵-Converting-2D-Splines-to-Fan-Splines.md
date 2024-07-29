This is not a recommended process as there are better ways to analyse splines but it provides a route to exporting polar coordinates.

1. Click on the **Batch** tab then the **Change Splines** subtab.
2. Select the DLC Tongue spline.
3. Select **Convert to Fan Spline**.
4. A submenu will appear with preformed fans with different origins and extents. The fan designed to fit the ultrasonic data with origin at the probe origin.

![image](https://github.com/user-attachments/assets/cfcb0533-4e9b-45ea-81e1-438155e35d43)

5. Check the Choose recordings tab has selected the recordings that you want to convert. Use the ![image](https://github.com/user-attachments/assets/3ed74048-58c2-4c9a-b303-54729447efd5) to change the selection.

![image](https://github.com/user-attachments/assets/c16b6ebc-c83e-4dcb-a111-bbf7064e31bf)

6. Return to the Change Splines subtab and click ![image](https://github.com/user-attachments/assets/3bd41dd6-83fa-4276-ab1b-61fb74cc2b17)

![image](https://github.com/user-attachments/assets/b53189f4-5c2f-4913-bb9e-aa0a75215bca)

<details><summary><img src=
"https://github.com/user-attachments/assets/0282f6c0-0c0f-487f-8bbd-aaac0e15f611"
></summary><sup>
Note that choosing this fan origin can result in loss of tongue contour where it is parallel to the fan axis (shown in red circle, above).
</sup></details>

7. Instead, create a new fan with its origin at the short tendon. This will guarantee the whole contour to be converted. ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) Right-click and choose **fan setup**.

8. Change the fan name to Short tendon. Set the cyan length measure from top to bottom of display and set length to ultrasonic depth + probe radius. Make sure the pharynx and dental labels are the right way round. If not, use ![image](https://github.com/user-attachments/assets/c98e6322-0daa-4586-a3a7-3009de7866e9) button. Click and drag the fan origin to the short tendon. 

![image](https://github.com/user-attachments/assets/1d41810d-6706-4c3e-91be-e918a7b12495)

9. Run **Convert to fan spline** but select the short tendon fan that you have just created.  The resulting converted spline completely matches the original Tongue spline. It is also based on an anatomical origin which will be consistent across sessions rather than a probe origin which may be in a different position.

![image](https://github.com/user-attachments/assets/fe8f03ec-d89a-4842-923f-291036ece2d4)

While there are many spline analysis options within AAA, splines may also be exported for analyses in R such as GAM.