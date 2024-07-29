DeepLabCut (DLC) splines are freeform splines with no restriction in shape. They are referred to as 2D splines in AAA. 

After you finish creating DLC splines, every ultrasound frame or video frame will have a spline **keyframe** with a unique spline. It is possible to manually edit these from the **keyframe** tab.

![image](https://github.com/user-attachments/assets/9003f79b-4b34-4121-8feb-bdd6847749e4)

To select a single keyframe:
1. Make sure the ![Image49](https://github.com/user-attachments/assets/a1b38a7b-b552-4046-b979-b47881342884) spline tab is selected. Use the ![image](https://github.com/user-attachments/assets/30b82f2e-bb48-46da-9ddf-18599e3c339c) buttons if it is not visible.
2. Click on a time in the list on the left. The spline will then turn orange to indicate that it has been selected.
3. The DLC_Tongue spline is controlled by 11 **knots** (control points) represented by ticks along the contour. Click near a tick and drag to move it around.

***
<details><summary><img src=
"https://github.com/user-attachments/assets/9bae846f-1935-49d2-8cbd-9a24711f9d06"
></summary><sup>
If you hold down the <Ctrl> key, then click and drag on the Ultrasonic Display, a contour will be drawn with the same number and relative spacing of knots, starting where you first click and ending where the drag ends. You can use this to hand draw the entire contour.
</sup></details>

***
### Moving and rotating 2D splines
The **Adjust 2D Spline** tab offers controls to translate and rotate whole splines. This is not very useful for tongue or lip splines and more often applied to [Fiducials](https://github.com/search?q=org%3Aarticulateinstruments+Fiducial&type=wikis). There is also a [Snake algorithm](https://github.com/search?q=org%3Aarticulateinstruments+Snake&type=wikis). This is intended to iteratively adjust the selected 2D spline to fit to the nearest bright edge. This function is not recommended. Used sparingly (clicked a couple of times) it may move the spline closer to a bright edge but extended use will distort the spline shape.  

The ![image](https://github.com/user-attachments/assets/1ff1ad7a-8390-473f-822f-1d19e2050d41) button reveals the parameters for adjusting the Snake algorithm behaviour. But this bright edge hunting algorithm is inferior to DeepLabCut and discouraged. The Track Ultrax button has been deactivated.

![image](https://github.com/user-attachments/assets/2cdec201-e339-4f49-9cb9-e5babcec7a14)

![image](https://github.com/user-attachments/assets/ce13688b-4d9d-407c-9ae3-303390a2073c)