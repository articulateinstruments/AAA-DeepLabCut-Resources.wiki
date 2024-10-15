AAA provides many tools to perform analysis along a single scan line, even though it does not directly have M-Mode. Most research methods which use M-Mode can be emulated using AAA.

### The 1<sup>st</sup> step is to fit a spline to the anatomy you are interested in, for example the tongue surface.<br>You can [learn how to automatically fit splines in the Basics of Recording, Analysis and Data Export tutorial](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-Basics-of-Recording,-Analysis-and-Data-Export#splining-data).

When you have a spline that follows the anatomy you want to measure, then there are 3 main approaches to emulate M-mode type analysis:
* [Where does the spline (eg. the tongue surface) **cross a fiducial line?**](#where-does-a-spline-eg-the-tongue-surface-cross-a-fiducial-line)
* [Where does the spline (eg. the tongue surface) **cross an ultrasound scanline?**](#where-does-a-spline-eg-the-tongue-surface-cross-an-ultrasound-scanline)
* [How does a spline point (eg. the tongue tip) **move within an arbitrary axis?**](#how-does-a-spline-point-eg-the-tongue-tip-move-within-an-arbitrary-axis)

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

You can click and drag the points at each end of the **Fiducial** to move it. Please move it into the position you want for your analysis.

![animation](https://github.com/user-attachments/assets/2361687f-ce7e-4ee7-89fe-2f28f8869920)

`Save and Close` the **Edit Splines** dialog. Then, open the **Analysis Values** dialog by using the menu bar at the top of AAA to click `Options`→`Analysis Values`→`Edit...`

![PSP Export](https://github.com/user-attachments/assets/310ee561-7999-4f40-ac65-0d0c3e6c4654)

The [Analysis Values](https://github.com/search?q=org%3Aarticulateinstruments+Analysis+Value&type=wikis) dialog shows a list of existing Analyses on the left, and a set of buttons to create new Analyses on the right.<br>For this tutorial, please click the `Spline` button on the right to create a new Spline based Analysis. The name you choose for it is important because you will refer back to this name later, so please choose an informative name. In this example, let's call it `Palate_Distance`

![image](https://github.com/user-attachments/assets/21c15d17-0ca3-4994-a0b5-dbdb46ffa9cf)

Use the controls in the centre of the **Analysis Values** dialog to specify what kind of analysis you want to perform. For this analysis, please choose the following:
* `2D Spline` tab because we're working with [2D splines](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-Basics-of-Recording,-Analysis-and-Data-Export#splining-data) (which includes all DeepLabCut splines).
* `Pos A` analysis, which measures where a spline intersects with a **Fiducial**.
* Now use the `Spline A` and `Fiducial N` drop-down boxes to choose your tongue surface spline (`DLC_Tongue` if you used DeepLabCut) and the **Fiducial** you just created.

![image](https://github.com/user-attachments/assets/3f60a242-d2e5-4df5-868b-e28ab894f829)


## Where does a spline (eg. the tongue surface) cross an ultrasound scanline?

## How does a spline point (eg. the tongue tip) move within an arbitrary axis?

