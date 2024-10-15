AAA provides many tools to perform analysis through a slice of the ultrasound image along a single scan line, even though it does not directly have M-Mode. Most research methods which use M-Mode can be emulated using AAA.

### The 1<sup>st</sup> step is to fit a spline to the anatomy you are interested in, for example the tongue surface.<br>You can [learn how to automatically fit splines in the Basics of Recording, Analysis and Data Export tutorial](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-Basics-of-Recording,-Analysis-and-Data-Export#splining-data).

When you have a spline that follows the anatomy you want to measure, then there are 3 main approaches to emulate M-mode type analysis:
* [Where does the spline (eg. the tongue surface) **cross a fiducial line?**](#where-does-a-spline-eg-the-tongue-surface-cross-a-fiducial-line)
* [How does a spline point (eg. the tongue tip) **move within an arbitrary axis?**](#how-does-a-spline-point-eg-the-tongue-tip-move-within-an-arbitrary-axis)
* [Where does the spline (eg. the tongue surface) **cross an ultrasound scanline?**](#where-does-a-spline-eg-the-tongue-surface-cross-an-ultrasound-scanline)

For these examples, we will investigate the tongue tip touching the palate. We can begin with a recording for which we have used DeepLabCut to spline the tongue surface. 

![PSP Export](https://github.com/user-attachments/assets/1ef90da3-bcac-4f66-87d0-7c0f7a110d8a)

## Where does a spline (eg. the tongue surface) cross a fiducial line?
First, create a **Fiducial** Spline. 

You can do this from the **Edit Splines** dialog, which you can open by right-clicking on the ultrasound image and selecting `Edit Splines`.

![PSP Export](https://github.com/user-attachments/assets/bfabe578-64ee-4852-b561-f4e642b9aae9)

Then, click on `New Spline` and choose to create a **Fiducial**.

![PSP Export](https://github.com/user-attachments/assets/89d6c34a-0f17-4010-af67-3c46ef64ce68)

You can change the name of the **Fiducial** you have created by editing its name at the top of the dialog. For this example we will leave it as "**Fid 1**".

![image](https://github.com/user-attachments/assets/4b492cfd-05a5-412f-8845-a704294a643b)

You can now see your new **Fiducial** on the ultrasound image behind the **Edit Splines** Dialog. When we prepare the analysis later, we will record the position along the fiducial at which the tongue surface spline intersects with the fiducial.

You can click and drag the points at each end of the **Fiducial** to move it. Please move it into the position you want for your analysis.<br>For this M-mode style analysis, please ensure that the 1<sup>st</sup> fiducial point (the one with the dotted line coming out of it perpendicular) is below and the other point is above, as shown in the animation below.

![animation](https://github.com/user-attachments/assets/2361687f-ce7e-4ee7-89fe-2f28f8869920)

`Save and Close` the **Edit Splines** dialog. Then, open the **Analysis Values** dialog by using the menu bar at the top of AAA to click `Options`→`Analysis Values`→`Edit...`

![PSP Export](https://github.com/user-attachments/assets/310ee561-7999-4f40-ac65-0d0c3e6c4654)

**Analysis Values** are time-series measurements and calculations for your recording. They can be used to see how things change over time, such as the tongue shape or the position of an anatomical feature.

The [Analysis Values](https://github.com/search?q=org%3Aarticulateinstruments+Analysis+Value&type=wikis) dialog shows a list of existing Analyses on the left, and a set of buttons to create new Analyses on the right.<br>For this tutorial, please click the `Spline` button on the right to create a new Spline based Analysis. The name you choose for it is important because you will refer back to this name later, so please choose an informative name. In this example, let's call it `Palate_Distance`

![image](https://github.com/user-attachments/assets/21c15d17-0ca3-4994-a0b5-dbdb46ffa9cf)

Use the controls in the centre of the **Analysis Values** dialog to specify what kind of analysis you want to perform. For this analysis, please choose the following:
* `2D Spline` tab because we're working with [2D splines](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-Basics-of-Recording,-Analysis-and-Data-Export#splining-data) (which includes all DeepLabCut splines).
* `Pos A` analysis, which measures where a spline intersects with a **Fiducial**.
* Now use the `Spline A` and `Fiducial N` drop-down boxes to choose your tongue surface spline (`DLC_Tongue` if you used DeepLabCut) and the **Fiducial** you just created.

![image](https://github.com/user-attachments/assets/3f60a242-d2e5-4df5-868b-e28ab894f829)

You've now created the Analysis Value.<br>`Close` the Analysis Values dialog.

If you are not currently using a [Task Window](https://github.com/search?q=org%3Aarticulateinstruments+Task+Window&type=wikis) which shows an **Analysis Value Chart**, please switch to one now. The "Analyse" task windows such as `Analyse Ultrasonic` contain Analysis Value Charts.  

Your new Analysis Value will be automatically plotted on the Analysis Value chart. It is a graph over time of the position at which the tongue surface intersects with the fiducial. If you placed the 1<sup>st</sup> fiducial point lower down and the 2<sup>nd</sup> point higher up then a high value on the graph means a high intersection point closer to the palate.

![image](https://github.com/user-attachments/assets/93dbcc88-9143-41d0-8f6b-ea8530dbcc2e)

If you see a sudden spike to zero on the graph then that means the spline no longer intersects with the fiducial, so the Analysis Value defaults to a value of zero. This occurs in the example above near the end of the recording, where the tongue tip retraction in the word _"rain"_ moves the tongue outside the fiducial.

If you want to change the fiducial position, you can do this just by opening the `Edit Splines` dialog again, selecting the fiducial, and clicking-and-dragging the fiducial points. You don't need to re-make the Analysis Value.

Please note, however, that if you are using a **Maths** Analysis Value then if you change anything such as a fiducial position you will need to use the menu at the top of AAA to select `Options`→`Analysis Values`→`Re-Calc Current Recording`.

![animation7](https://github.com/user-attachments/assets/1bf63640-a67b-4480-95fb-cf338b4dafb0)

If you want to change the colours of your Analysis Values or smooth them, please [read the Basics of Analysis tutorial](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-Basics-of-Recording%2C-Analysis-and-Data-Export#analysing-and-measuring-data-using-analysis-values).

## How does a spline point (eg. the tongue tip) move within an arbitrary axis?
This is very similar to the approach [described above](#where-does-a-spline-eg-the-tongue-surface-cross-a-fiducial-line), but uses a different type of Analysis Value.

Please perform the steps in the approach [described above](#where-does-a-spline-eg-the-tongue-surface-cross-a-fiducial-line), but when placing the Fiducial we will instead be using it as a set of axes used as the reference frame for our analysis. 

![image](https://github.com/user-attachments/assets/1f4b0ff2-5e57-4c17-8111-965ff6e52cc3)

Fiducials have a dotted line that comes out from the 1<sup>st</sup> point perpendicular to the fiducial. This dotted line represents a y-axis line, and the solid line of the fiducial represents an x-axis.<br>Consider it like a graph, and consider how the point you want to measure will move within this coordinate space.

![image](https://github.com/user-attachments/assets/b7e22b6f-0c0b-4f7b-8f4c-85f57357711c)

You can move the points of the fiducial to rotate this coordinate space as well, which is useful if you don't want the x and y axes to be in-line with the x and y axes of the screen.

Moving the 2 points of the fiducial closer together or further apart adjusts the scale of this coordinate space. The distance from the 1<sup>st</sup> point of the fiducial to the far ends of its x-axis and y-axis will be 1.0 for the purposes of analysis.

In this example, let's suppose that we want to measure the vertical movement of the tongue tip. Because of this, let's place the fiducial horizontally so the dotted y-axis is vertical, as shown in the image above. We can adjust how far the 2<sup>nd</sup> fiducial point is from the 1<sup>st</sup> point so that the movement of the tongue tip will move within the area of the coordinate space we have created.

**Next**, when we create the **Analysis Value** we make a `Spline` analysis value that a `2D Spline` `y co-ord` analysis.

![image](https://github.com/user-attachments/assets/df367b7f-8805-4a11-8d4b-7dd6cf92a05f)

This analysis measures how a single point moves within the 2D area defined by the Fiducial. 
* Set `Spline A` to the spline you want to measure, for example `DLC_Tongue` for the DeepLabCut splined tongue surface.
* Set `Knot A` to the index of the knot you want to measure the movement of. The `DLC_Tongue` spline has 11 knots in it, which begins at index 0 for the most posterior knot at the vallecula, through to index 10 for the tongue tip. 
* Set `Fiducial N` to the fiducial which you want to define the coordinate space. 

In the resulting graph, a high value means the spline knot is positioned high in the coordinate space's y-axis. A low value means the knot is positioned low in the coordinate space.

![image](https://github.com/user-attachments/assets/7b1a8bdf-3b31-4c6e-8c8f-2e1e303dd276)

You can also make an Analysis Value that uses `x co-ord` to measure the movement of the point within the x-axis of the coordinates defined by a fiducial.

## Where does a spline (eg. the tongue surface) cross an ultrasound scanline?
The best way to do this is to use the same approach as in the first method [described above](#where-does-a-spline-eg-the-tongue-surface-cross-a-fiducial-line), and place the fiducial so that one end of it is at the probe origin and the other end is at the far side of the ultrasound image. This most closely emulates M-mode based analysis of how the tongue surface moves along a single ultrasound scanline.

There is another way to achieve this, but **the method below is not recommended if you are using 2D splines** (such as DeepLabCut splines) because it is more difficult to do and cannot correctly measure retroflex tongue movements. If you still want to do it anyway, then instructions are as follows:
* Right-click on the ultrasound image and open the `Edit Splines` dialog.
* Click on the `Batch` tab at the top, then click on the `Change Splines` sub-tab below it.
* On the left, use the checkboxes to tick the spline you want to measure, for example the `DLC_Tongue` spline is the DeepLabCut tongue surface spline.
* On the right, click `Convert to Fan Spline` and select the ultrasound system you're using. AAA suggests the ultrasound system it thinks you have by highlighting it with a colored tick.

![image](https://github.com/user-attachments/assets/8d3b76d3-16c2-47f1-9470-7194fe1eef0d)

* Then, click the `Change all` button. This creates a new spline that's a copy of your current spline with the suffix `_Fan` added to its name. This leaves your previous spline unchanged so your data is safe.<br>For example, if you were using the `DLC_Tongue` spline then the new copy is called `DLC_Tongue_Fan`.
* Click `Save and Close`.

The new spline is a [Fan Spline](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-Basics-of-Recording%2C-Analysis-and-Data-Export#splining-data) instead of a [2D Spline](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-Basics-of-Recording%2C-Analysis-and-Data-Export#splining-data). The ultrasound image is made up of 42 scan-lines, and a Fan Spline spans all 42 of them. For each scan-line, the Fan Spline has a knot which is positioned at a certain distance along the scan-line. The image below shows the positioning of the 42 knots for the converted `DLC_Tongue` in this example.

![image](https://github.com/user-attachments/assets/c5d98bd8-5fdc-4a34-9150-68ea4bc4e115)

Next, create an **Analysis Value** in the same way as is done in the first method [described above](#where-does-a-spline-eg-the-tongue-surface-cross-a-fiducial-line). 
* Set the `Spline A` to the `_Fan` version of the spline you want to measure. In this example that would be `DLC_Tongue_Fan`.
* Set `Fan N` to the N<sup>th</sup> scan-line of the 42 scan-lines in the ultrasound image. This is like choosing which scan-line in ultrasound M-Mode you want to measure. By default, the scan-line 0 is the leftmost, and scan-line 41 is the rightmost. You can define the fan and its orientation by right-clicking the ultrasound image and selecting `Fan Setups...`

![image](https://github.com/user-attachments/assets/f99da0f1-301e-4100-9100-7cccac832c2d)

![image](https://github.com/user-attachments/assets/46e51ca6-9240-4929-ab50-2b04a1aae81f)

## Troubleshooting

If the your **Analysis Value Chart** is showing a flat line with an apparently zero value throughout, try the following:
* Use the menu at the top of AAA to select `Options`→`Analysis Values...`→`Re-Calc Current Recording`. 
* Right-click the **Analysis Value Chart** and select `Zoom`→`Zoom each to fit`.
* Open the Analysis Value dialog using the menu at the top of AAA to select `Options`→`Analysis Values...`→`Edit...`, and then check all the names of the splines and fiducials you have specified in each Analysis Value. Check that their spelling is correct and they have the correct number of spaces in the names (eg. `Fid1` and `Fid 1` are different).
