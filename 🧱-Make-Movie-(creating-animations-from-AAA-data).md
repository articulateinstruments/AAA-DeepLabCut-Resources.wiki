The **Make Movie** dialog allows the whole or selected part of the currently loaded recording to be exported as a movie (with sound) in .AVI format. 

This function is intended for creating movies with combined data streams e.g. ultrasonic and lip camera together, to add to a presentation.  There is a separate export files dialogue for batch exporting whole files of ultrasonic or camera video and a separate export data dialogue for batch exporting annotated regions of ultrasonic or camera data as videos.

***
### How to make a movie
1. To save the entire recording, make sure the cursor in the wave window is selecting a single point in time. To save a region of the utterance, select that region by clicking and dragging in the waveform window.

![image](https://github.com/user-attachments/assets/ab92c1e1-1321-4fd1-bf05-3b55db7936be)

***
2. Next, ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) right-click in the ultrasonic or video (or EPG) window and select Make Movie from the popup menu to show the dialog.

![image](https://github.com/user-attachments/assets/33b17592-a091-40d0-aa8b-0a9cdea83d6b)

***
3. The filename will default to **_<AAA folder path>_\ExportedFiles\AVI.avi**.

***
4. The **Frame rate** will default to 25 which is sufficient for a presentation video and saves space but you can choose to export at the frame rate of the data stream you clicked on to bring up the dialog. In this example we clicked on the ultrasonic display so the frame rate option is every ultrasonic frame.

***
5. You can configure the layout of the movie image by clicking on a panel and moving it to a different position. Or to remove it from the layout, drag it to the list on the right. To add a display type drag it from the list on the right onto the layout in the position you want it.  

***
6. Set the resolution of the output.  `720 x 540` is most reliable for good detail  in a `4 x 3` aspect ratio. Or `320 x 240` is the size of the video needs to be smaller.  

<details><summary><img src=
"https://github.com/user-attachments/assets/78d1a83e-a228-4f51-a903-7fbe599d2a0d"
></summary><sup>
AAA uses Video for Windows to export videos and it refuses to export some resolutions sometimes. For example 640 x 480 often generates a memory error.  In such cases, try a different resolution.
</sup></details>

***
7. Click ![image](https://github.com/user-attachments/assets/f46b1460-7baa-4757-8610-df64ff84c4c5). The processing subwindow will appear and process every frame. Then a window will appear where you should select **x264vfw codec** for exporting the video as this generates smaller files without losing detail.

![image](https://github.com/user-attachments/assets/39cd9d97-db95-4d61-91e3-001018ff24e8)
![image](https://github.com/user-attachments/assets/ce6f8d4a-ba85-4831-8f5e-3577e5aba159)

***
8. Click ![image](https://github.com/user-attachments/assets/f46b1460-7baa-4757-8610-df64ff84c4c5) in the Video Compression widow and the file should save to the location specified in step 1.  If you get an error, try a different resolution in step 6.

***
### Refining the Movie
A default `4 x 3` aspect ratio may result in an untidy arrangement of windows in the resulting movie. 

![image](https://github.com/user-attachments/assets/72b890ae-b64a-4b3d-acfe-daf1229e6cf0)
![image](https://github.com/user-attachments/assets/34d3b9ed-706c-4aa6-b7af-b3f42e3b11fd)

***
Change aspect ratio to for example `9 x 4` so the ultrasound and lip video fill the screen.

![image](https://github.com/user-attachments/assets/1f267877-45f5-4008-90ec-7f2fcba386e8)
![image](https://github.com/user-attachments/assets/c5c95c96-9baf-4195-aea8-5576c96dfe14)

***
Change the background colour to match the ultrasound background.

![image](https://github.com/user-attachments/assets/afc128ee-bb16-43ac-88a6-45f49ab6f640)
![image](https://github.com/user-attachments/assets/6fb3c006-2cac-4b05-a28d-7361c9f1a154)

***
![image](https://github.com/user-attachments/assets/a8a0ec59-f3d3-4c1a-866c-14b1f6cfeaf5) does not do anything. If you would like this feature then contact us.
