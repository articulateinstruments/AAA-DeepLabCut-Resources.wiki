**Please choose appropriate video settings for your needs before you record video data**.<br>The default settings in AAA should be good for most people, but you can change the settings to suit your needs. 

<details><summary><img src="https://github.com/user-attachments/assets/d0d658a3-42f5-428f-b4fa-a8f2a4e99652"></summary><sup>Video data you record is not automatically synchronised when you record it. You must tell AAA to synchronise your video data after you have recorded it. This differs from Ultrasound data which is automatically synchronised the first time you load the recording to view it.</sup></details>

First, please ensure that you are viewing a [Task Window](https://github.com/search?q=org%3Aarticulateinstruments+Task+OR+Window&type=wikis) in AAA which has a video display. For example, the `Record Video (Ultrasound)` Task Window that is provided with AAA has a video display in the bottom-right.

![Image3](https://github.com/user-attachments/assets/f5a22181-9aa3-4bf7-a478-da914a369b92)

To open the Video Setup dialog, please right-click the video display and choose `Video Setup...`

![video guide image 1](https://github.com/user-attachments/assets/7a346d83-d8fb-4eb1-8701-ed4d0a9035f4)

![image](https://github.com/user-attachments/assets/10def8d7-570e-4672-b81e-b923aa4f4f41)

The Video Setup dialog contains 5 pages which you can navigate using the tabs at the top:

* **Sync Hardware**
  <br>This page lets you choose how your video data will be time-synchronized with your audio data.
  <br>You should set this up before you start recording.
  <br>

* **Sync New Recording**
  <br>This is the page where you perform synchronisation for data you have recorded. 
  <br>You can control how far apart video frames are and when they should start relative to the audio.
  <br>

* **Adjust Old Recording**
  <br>This page lets you adjust the synchronisation for recordings which you have previously synchronised.
  <br>

* **Video**
  <br>This page lets you select how your video hardware sends data to AAA.
  <br>You can also adjust the colour format, brightness, contrast and hue.
  <br>

* **Memory**
  <br>This page lets you choose how much of your computer's memory AAA will use to store video data as you record it.
  <br>If you plan to create long video recordings (over 45 seconds), please use this page to allocate more memory.
  <br>

* **Live Tracker**
  <br>This page provides a way to access the DeepLabCut controls, which you can use to view an estimate of the tongue surface shown overlaid on your tongue in real-time.
  <br>

## How to synchronise video data with audio and ultrasound
1. On the `Sync Hardware` page please select whether you have a SyncBrightUp device, a BrightUp device _(older; no longer sold)_, or no video sync device.
2. Select which audio `Channel number` your sync device is connected to. If you have followed the [hardware setup guide](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-set-up-your-hardware-correctly) then please use **Channel 2**.
3. On the `Sync New Recording` page, please set the `Frame Rate` to:
    * `59.94` if your video signal **should** be de-interlaced _(if you purchased a video camera from us, please select this)_.
    * `59.97` if your video signal should **not** be de-interlaced.
4. In the `Batch Sync` area of the page, please tick the `De-interlace` box if your video signal should be de-interlaced _(if you purchased a video camera from us, please tick this box)_. 
5. Use the date selections `From` and `To` to select a range of dates within which to synchronise all video recordings. 
6. Click `Sync/offset/set rate` to perform synchronisation.

![video guide image 2](https://github.com/user-attachments/assets/465d56ab-520a-41fe-b2f3-994ed41bd529)

7. Close the Video Setup dialog you have been using.
8. Click on one of your recordings to view it. 
9. Look through the recording by clicking and dragging the mouse in the [video timeline](https://github.com/search?q=org%3Aarticulateinstruments+Video+OR+Chart+OR+Timeline+OR+Task+OR+Window&type=wikis) _(aka. video chart)_ and verify that a white square appears in the top-left corner of the video at the same time as the 4 tones of the video sync signal occur in the audio channel that you selected in part 2 above.