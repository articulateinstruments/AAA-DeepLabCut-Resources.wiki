[![Animation showing a spline which has been automatically fit to the tongue surface, as well as tracking the hyoid, mandible and short-tendon](Pages/Basics-of-Recording-and-Analysis/spline_demo.gif)](Pages/Basics-of-Recording-and-Analysis/spline_demo.gif)

The Ultrasonic Display is a large, approximately square region of the screen that shows an ultrasound image. By default it has a black background with ultrasound reflections shown in white. If you cannot see it in AAA, you might be in a [Task-Window](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B1-Task-Windows) that doesn't show this display. 

* If you don't have a recording loaded, then the display shows live data from your ultrasound probe. 
* If you don't have a recording loaded _and_ you don't have an ultrasound probe plugged in, then the display shows a blank rectangle. 
* If you have a recording loaded, then the display shows a the currently selected time-point in the recording.
* If you have a recording loaded but the recording was made _without_ an ultrasound probe plugged in, then the display shows a blank rectangle.

Appearance and functions associated with the ultrasonic display are accessed via a ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right-click popup menu. It looks very slightly different depending on whether a recording is loaded or it is in live mode ready to record. In live mode the Mean Image and Optical flow  settings are not present.

![image](https://github.com/user-attachments/assets/d57395dd-864c-4f16-b6e9-60ac098f10f1)

***
## Controlling appearance of the ultrasonic display
The ultrasonic image can be controlled to adjust the brightness and contrast, elements such as splines, fan grids or the ultrasound image itself can be made visible or invisible and background colour can be changed to suit publication requirements

***
### Show ultrasonic, splines, fan
The Edit Splines dialog allows the colour, boldness and visibility of individual splines to be controlled.

![image](https://github.com/user-attachments/assets/aee65bcf-614f-4d6a-bc3b-1d8d6bfbd1b6)

![image](https://github.com/user-attachments/assets/2f6e5994-cb7e-4f21-b4f0-f5fb9b7960f3)

***
### Display options dialog
The background colour can be changed using the Display Options sub-dialog.

![image](https://github.com/user-attachments/assets/42449c63-5cb4-4111-ac22-f658e6784ff8)

![image](https://github.com/user-attachments/assets/d01dd444-c499-4435-85f0-f17ea0a32490)

![image](https://github.com/user-attachments/assets/4433484c-bf0e-4781-b65c-f32c015f3fbd)

***
The **Interpolate scanlines (default)** option can be switched off to view the scanlines that are interpolated to fill the gaps in between. It is representative of the raw data from which the image is created.

![image](https://github.com/user-attachments/assets/e07b87db-46ae-4b98-9c91-4327a44ade11)

![image](https://github.com/user-attachments/assets/99277eb9-5012-4ecb-98d7-5d5e9c2bae1f)

***
The **Show raw ultrasonic display** option shows a floating display of the raw scanline data before it is fanned out.

***
The **Draw ultrasound faster** option only affects the live display and is explained in the section on recording data.

***
The Brightness and contrast controls adjust the image appearance. They change the image that is sent to DeepLabCut and so the settings can have an effect on the accuracy of the spline contour estimation.  Medium values for **Brightness**, **Contrast** and **Enhance Contrast** are recommended. As is a low **Rejection** value. Enhance Contrast shifts the contrast to apply to the region near to or far from the probe surface. 

![image](https://github.com/user-attachments/assets/8dc1750c-08cf-4ac6-9571-e251817a747b)

![image](https://github.com/user-attachments/assets/5ca55a82-0bdf-49da-9e24-ebbf6cd0f8f1)

The above image shows high contrast and rejection. These settings are not recommended due to a loss of information in the image. 

***
The **Apply Dynamic Resolution** function is not recommended for most AAA users. It was introduced as a means to speed up drawing and live spline fitting on low-end computers, but it has an undesireable effect on image scaling.  

***
The **Filter** tab offers a range of image filtering techniques.  They were introduced to provide options for reducing speckle and creating a subjectively more pleasing image. However we recommend not using any of the options for analysing data with the exception of **Use dithering to anti-alias** which improves the interpolation of the raw data.  All of the other filters distort the image data and, as with the brightness and contrast controls, they will affect the performance of DeepLabCut.

![image](https://github.com/user-attachments/assets/5ec260b4-53ff-4318-aab2-e7e986e537f6)

![image](https://github.com/user-attachments/assets/2affcd29-bea3-4379-96ac-e93cff41828a)

The above application of smoothing reduces speckle but spreads pixels and can reduce DeepLabCut accuracy.

***
### Image (Zoom)
The image submenu allows the ultrasound image to be zoomed in or zoomed out.

![image](https://github.com/user-attachments/assets/c1774bf0-dd52-4365-acf2-96c022096dc6)

**Image limited to input resolution (Fit to window)** limits the image so that the image is never stretched to fill the display window. Checking this setting, the image is shrunk to fit the window or if the window is larger than the image, it will be padded with white space. If the option is unchecked then the image can be stretched beyond its true size to fill the window. In practice, Micro ultrasound images have around 900 pixels per scanline and so will nearly always fill the window without stretching the image.  i.e. the image is nearly always shrunk to fit the display window.

* Each time **Zoom In** is clicked the image will zoom in by 20%. 
* Each time **Zoom Out** is clicked the image will zoom out by 20%.
* **No Zoom** resets the image to unzoomed standard view.

Once zoomed in, select **Move Image** then click and drag on the image to change the part that is visible. It only activates one-shot click and drag. Click on **Move Image** again if further adjustment is required.

Zoom will remain set while a recording is being analysed but defaults back to un-zoomed when a new recording is selected. If a different behaviour is preferred, please contact Articulate Instruments and we can adjust.

**Rotate** and **Rotate video…** currently do not do anything. Please contact Articulate Instruments if this function is desired.

***
### Mean image
The **Mean Image** option was intended to provide an averaged ultrasound image for the selected region but has not been implemented.  Please contact Articulate Instruments if this function is desired.

***
### Optical Flow
**[[See here for information on Optical Flow.|🧱-Optical-Flow]]**

***
### Copy Bitmap
This function copies the visible ultrasonic or camera video image as it appears on screen at the screen resolution and places it on the clipboard. For a higher resolution, use the grab bars to enlarge the footprint of the ultrasonic/video window within the task window, then click copy bitmap. To copy into a document or slideshow simply click paste.

<details><summary><img src=
"https://github.com/user-attachments/assets/353b8df8-6a42-43e7-bc95-75d53016d85b"
></summary><sup>
Copy Bitmap does not copy Optical flow or Overlays. It only copies the image and any visible splines.
</sup></details>

