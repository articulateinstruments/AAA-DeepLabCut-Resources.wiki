<details><summary><img src=
"https://github.com/user-attachments/assets/ba954ca8-99b5-4516-beb6-5a70312367f5"
></summary><sup>
You can only automatically fit 2D splines with machine learning if you installed this optional feature when you installed AAA. If you don’t have it, you can add it to your existing installation of AAA by running the AAA installer again, and selecting only the machine learning component during installation.
</sup></details>

> Contents of this page:
> * [How to fit splines to one recording](#How-to-fit-splines-to-one-recording)
> * [How to fit splines to many recordings at once](#How-to-fit-splines-to-many-recordings-at-once)

***
### How to fit splines to one recording

1. Load the recording you want to fit a spline to.

<details><summary><img src=
"https://github.com/user-attachments/assets/1d8fcb68-bda6-422d-999f-bedee8b7d7b1"
></summary><sup>
Ultrasonic and video data streams are stored and processed separately and when splines are generated they are associated with either video or ultrasonic. This prevents lip video splines appearing on an ultrasonic tongue image and vice versa.
</sup></details>

2. Open the Edit Splines dialog. To do this, ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right-click on the ultrasonic display in any task window or the video display.

![image](https://github.com/user-attachments/assets/7afa5997-ee0e-4ffa-a61e-ecaee54dbfe8)

![image](https://github.com/user-attachments/assets/e6454022-4df7-4642-ad38-dd62be190599)

3. Use the tabs at the top to go to the `Fit Spline` tab.
4. Choose `DeepLabCut` as the `Autofit Method`.
5. Click `Go to Batch DeepLabCut Settings`.

![image](https://github.com/user-attachments/assets/219d31de-7688-4385-9205-c7e228c7a7ab)

<details><summary>
6.  <i>[Optional]</i> Click on <code>Choose DeepLabCut Model / Settings</code> and select which DeepLabCut model you would like to use to add splines to your data. <br><i>(Click here for an image showing this)</i>
</summary><sup>
<br><img src=
"https://github.com/user-attachments/assets/7a549ac2-5708-4f39-9655-a74c78d48489"
>
</sup></details>

7. Use the list on the right to select which splines you want to be added to your data.
8. Use the controls in the bottom-left to inform AAA which direction the tongue-tip is facing in the ultrasound image.
9. To initiate the automatic spline fitting process, click `Process`.


<details><summary><img src=
"https://github.com/user-attachments/assets/52c345f4-98d5-4718-a169-6a64b2975e20"
></summary><sup>
How long DeepLabCut takes will depend on what GPU and CPU your computer has. 
If you have an ordinary office PC then automatically fitting splines might take as long as 20 times real time (i.e. 30 minutes of recorded data might take 10 hours to process).  
For a fast modern computer it’s approximately 8 times real-time (i.e. 4 hours for 30 minutes of data).
If your computer contains a NVIDIA GPU then it’s approximately 2x real-time (i.e. 1 hour for 30 minutes of data).
</sup></details>

Please note that DeepLabCut Live, which is what AAA uses, is not compatible with Nvidia cards of the 5000 series or newer (for example the RTX 5060). If you have a GPU like this, you can still use DeepLabCut in AAA, it will just be slower because it will use your CPU instead.


***
### How to fit splines to many recordings at once
Batch Splining lets you choose what spline(s) to add at the beginning, then it will fit splines to many recordings at once according to those settings.

1. Load one of the recordings that you want to fit a spline to. It doesn't matter which one.
2. Open the Edit Splines dialog. To do this, ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right-click on the ultrasonic display in any task window or the video display.

![image](https://github.com/user-attachments/assets/7afa5997-ee0e-4ffa-a61e-ecaee54dbfe8)

![image](https://github.com/user-attachments/assets/ed6b31fe-da6a-4c41-9034-dc8362656f7a)

3. Use the tabs at the top to go to the `Fit Spline` tab.
4. Choose `DeepLabCut` as the `Autofit Method`.
5. At the top of the dialog click the `Batch` tab and then click the `Choose Recordings` sub-tab.


![image](https://github.com/user-attachments/assets/f2814a2c-b5ba-476f-aab8-88f8838a682e)

6. Click the `Recordings` or `Annotations` button to choose whether you want to fit splines to entire recordings or only to annotated regions of recordings. 
7. Click the `Change Filter` button and select which recordings or annotations you want to fit splines to.<br>When you save the filter, you will see a list of your selected recordings or annotations. Please check that it looks correct.
8. Click on the `Process Batch` sub-tab.

![image](https://github.com/user-attachments/assets/a85441cd-368a-412d-b11a-22a09f8510c7)

Check that the specification at the top confirms: 
* You are using the DeepLabCut method.
* You are using the Tongue model if ultrasonic or Lip model if lip video.
* It is set to spline every ultrasound frame.

<details><summary>
6.  <i>[Optional]</i> Click on <code>Choose DeepLabCut Model / Settings</code> and select which DeepLabCut model you would like to use to add splines to your data. <br><i>(Click here for an image showing this)</i>
</summary><sup>
<br><img src=
"https://github.com/user-attachments/assets/7a549ac2-5708-4f39-9655-a74c78d48489"
>
</sup></details>

7. Use the list on the right to select which splines you want to be added to your data.
8. Use the controls in the bottom-left to inform AAA which direction the tongue-tip is facing in the ultrasound image.

<details><summary><img src=
"https://github.com/user-attachments/assets/5f428ecd-dfab-4fbd-8470-8051b132df1c"
></summary><sup>
If you check Monitor Progress then the ultrasound display will show the splines being fit in real time.
This slows down the spline fitting process, but it is useful to check that it is behaving as you expect.
</sup></details>

9. To initiate the automatic spline fitting process, click `Process`.

