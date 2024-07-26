The Edit Splines dialog is the interface for creating and editing splines based on either ultrasonic or video data. To access the Edit Splines dialog, ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right-click on the ultrasonic display in any task window or the video display.

![image](https://github.com/user-attachments/assets/7afa5997-ee0e-4ffa-a61e-ecaee54dbfe8)

<details><summary><img src=
"https://github.com/user-attachments/assets/1d8fcb68-bda6-422d-999f-bedee8b7d7b1"
></summary><sup>
Ultrasonic and video data streams are stored and processed separately and when splines are generated they are associated with either video or ultrasonic. This prevents lip video splines appearing on an ultrasonic tongue image and vice versa.
</sup></details>

***
### DeepLabCut Batch Process 
It is recommended to use the fully automatic DeepLabCut Batch processing to spline every frame for every recording in the session that has just been recorded.  There are different models for splining tongue contours or front facing lip camera. If you have an ordinary CPU processor then this might take as long as 20 times real time (i.e. 30 minutes of recorded might take 10 hours to process).  For a faster processor more like 8 x real-time ( i.e. 4 hours for 30 minutes of data) and if you have an NVIDIA GPU configured then more like 2 x real-time (i.e. 1 hour for 30 minutes of data). This process will estimate the contour at the timepoint when the ultrasonic/video frame is generated and the spline will be linearly interpolated for time points in between.

1. Use the batch sync process (see separate section) to make sure all your recordings are synchronised for audio-video and audio-ultrasonic. 

<details><summary><img src=
"https://github.com/user-attachments/assets/897467b6-357d-4176-a163-c0e2f2cf49fe"
></summary><sup>
Ultrasonic data is only synchronised when viewed for the first time and video data is not automatically synchronised.  Both require explicit batch synchronisation to be sure.
</sup></details>

![image](https://github.com/user-attachments/assets/57faaea2-c306-4cd4-b016-5df3ec57b558)

Tick marks above ultrasonic chart should line up with pulses on channel 2.

2. Select the **Fit Spline** tab.

![image](https://github.com/user-attachments/assets/c8e5a103-e645-4c4d-bc90-06a814ada4b7)

By default the Autofit method should be set to **DeepLabCut** and the keyframes region should be set to **All of recording**.

The ![image](https://github.com/user-attachments/assets/b44e13ae-2334-4566-90f9-23d144a5bc15) button will take you to a dialog to select the appropriate model.  It defaults to the best tongue model so if you want to estimate lips you need to click this and change the model. Click ![image](https://github.com/user-attachments/assets/e160abe1-fb30-437e-a22e-65a63da1e13f) or click the Batch tab.

3. Under the ![image](https://github.com/user-attachments/assets/f8bf7db0-19e8-4112-8891-b752cbbd3631) subtab make sure the ![image](https://github.com/user-attachments/assets/5a4907fe-a46b-4390-84a4-1d14a04048e5) button is selected and click the ![image](https://github.com/user-attachments/assets/905424f9-fb28-43be-90a7-090965bce3a6) button. Then set the filter to Current client and **All recordings**. The box will then show all the recordings for the current client.
