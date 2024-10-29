_Throughout AAA and this documentation, the term "sync" is used as a short way of writing "synchronisation"._

**If you have a research ultrasound system**, then AAA synchronises recordings using an electronic signal that is created by your ultrasound system which is received by your computer as sound on one of your microphone audio channels. AAA listens to this electronic audio signal and uses it to place each ultrasound frame at the exact time the ultrasound machine recorded it. This process requires the Pulse Stretch ("PStretch"), which is a device made by us at Articulate Instruments that converts the ultrasound machine's signal into a format that AAA can understand.

**If you have a visual feedback ultrasound system**, then AAA approximately synchronises your data from the timings of when AAA receives ultrasound images, and you can adjust it manually to improve the accuracy.

<details><summary><img src=
"https://github.com/user-attachments/assets/89eba3e5-d341-480a-898f-637b2182c23c"
></summary><sup>
The sync signal consists of many tiny pulses. Each time the ultrasound system records an ultrasound image, it produces one pulse. AAA places one ultrasound image at each pulse. Like all electronic signals which are transmitted through wires, the sync signal can experience noise, which can look like tiny pulses. To stop AAA accidentally interpreting noise as a real sync pulse, AAA expects each sync pulse to be of a certain height and length.
</sup></details>

***
1. **First, please ensure that you have successfully completed all parts of the [First Time Setup tutorials](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-First-time-setup).**<br>Please pay particular attention to the [hardware setup](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-set-up-your-hardware-correctly), as synchronisation cannot work if there are any mistakes in how your equipment is connected together.

***
2. **Run AAA.**


***
3. **Right-click ![Right-Click](https://github.com/user-attachments/assets/ee27277a-1278-414c-b71e-f964ca5fd0fb) on the ultrasound image and then click `Ultrasonic Setup` → `Sync Recording...`**

   ![7rvOKdpH1FohRenb](https://github.com/user-attachments/assets/2a26862f-e135-40d6-aa33-a54cbf4b64be)

   The _Sync Recording_ dialog provides options that control how AAA synchronises new recordings and existing recordings.

   ![image](https://github.com/user-attachments/assets/88c83052-352f-4d34-a62e-54b899a9def2)

The process of synchronising is easy. Please follow through each of the questions listed below.

***
### Does your ultrasound system have a frame strobe port and do you have a PStretch?

Articulate Instruments provides 2 different kinds of ultrasound systems. 
* **Research systems** provide a synchronisation signal which comes out of a "Frame Strobe" port on the ultrasound scanner. If you have this then you also need a PStretch to convert the signal into a format that AAA can understand.
* **Visual feedback systems** do not provide a synchronisation signal and so cannot be automatically synchronised. If this is the case, then AAA can estimate the synchronisation instead.

If you have a research system then please use the controls shown below to say that you have a synchronisation signal.
<br>If you have a visual feedback system, please use the controls shown below to say that you **don't** have a synchronisation signal, then [skip to the section at the bottom of this page](#adjusting-ultrasound-frames-if-you-dont-have-a-synchronisation-signal).

_In AAA version 221.5.1 to version 221.3.9:_
<br>![image](https://github.com/user-attachments/assets/bfc18366-09b8-4c44-a824-ca00ef51a153)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/6a3f56bd-dcfc-4ac7-8c0b-eeaa77f8978d)



***
### Which audio channel is the sync signal on? 

The audio channel that the sync signal appears on is determined by how you connected your hardware. If you did it correctly according to the [hardware setup guide](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-set-up-your-hardware-correctly), then it should be on Channel 2.

_In AAA version 221.5.1 to version 221.3.9:_
<br>![image](https://github.com/user-attachments/assets/e493c5a3-56d6-43ab-97c2-84c9c400ae60)


_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/0d1f4d99-140f-4540-8b33-14fbfbcd0112)



***
### How loud is each of the sync pulses? 

Any pulse smaller than this height is assumed to be noise and is discarded. The height of your sync pulses is controlled by the Gain dial on your Focusrite soundcard for the audio channel that the PStretch is connected to. **Please turn this dial clockwise as far as possible without it turning orange or red; it should be the highest value possible while still being green**. In other words, it should be as high as possible without clipping.

![image](https://github.com/user-attachments/assets/41f76444-367f-4b99-baaa-970456d570a8)

The height of a sync pulse in AAA is not measured with any units, so please experiment with different values to find what works for you. If your Gain is as high as possible without clipping then a threshold of 4000 should work well.

_In AAA version 221.5.1 to version 221.3.9:_
<br>![image](https://github.com/user-attachments/assets/5c9f5423-eb2a-4c80-b814-45ad09a4a1d7)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/b64c7784-89c2-4d63-a656-1fa3dfc6efc9)


***
### Are you recording synchronised video at the same time?

Video synchronisation also uses pulses on an audio channel. The most common hardware setup puts the video sync pulses on the same audio channel as the ultrasound sync pulses. This means that AAA needs to know where to expect video sync pulses so it doesn't misinterpret them as ultrasound sync pulses. The video sync pulses happen before the ultrasound, and AAA waits for the video sync to happen before starting the ultrasound recording. You can control how long AAA waits to start recording ultrasound using the [ultrasound settings](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-change-your-ultrasound-settings#delay-acquisition-delay-acq).

This setting tells AAA what is the earliest time it should expect to see the ultrasound sync signal.

**If you're not recording any video at the same time as ultrasound, then set this to zero.
<br>If you are recording video at the same time as ultrasound, set this to 800, and then [use your ultrasound settings to set an acquisition delay of 1000 ms](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-change-your-ultrasound-settings#delay-acquisition-delay-acq)**.

_In AAA version 221.5.1 to version 221.3.9:_
<br>![image](https://github.com/user-attachments/assets/ee194b61-70ee-492e-b65c-d4c960cc65e4)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/201b67e0-b391-4f4b-8d3b-9c307959c2e0)


***
### Synchronising your currently selected recording using the settings you chose

To synchronise the recording you have currently selected, you can click the button shown below:

_In AAA version 221.5.1 to version 221.3.9:_
<br>![image](https://github.com/user-attachments/assets/08d9d5d5-519d-4ae1-b9b6-7542c20968b2)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/c9095c88-81e8-4f87-b02a-2228633f0066)


***
### Synchronising many recordings at once using the settings you chose

If you want to synchronise many recordings as a single batch process, you can choose which recordings you want to be synchronised:
* You must specify a range of dates. Every recording that is on one of these dates or in between them will be synchronized.
* You must choose if you want only the recordings that were made for your currently selected client to be synchronised _(the `current client only` box is ticked)_ or if you want the recordings for all clients between the dates to be synchronised _(the `current client only` box is not ticked)_.
* You must choose if you want the ultrasound frames to be moved to the right (further into the future) relative to the audio by an extra amount, using the shift/offset number. If you don't want them to be moved by an extra amount, set the shift/offset to zero.

_In AAA version 221.5.1 to version 221.3.9:_
<br>![image](https://github.com/user-attachments/assets/bc10c999-96f7-45df-b12b-54cad315426e)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/325728e0-dbb3-4935-9972-d5f68f743112)

***
### Adjusting ultrasound frames if you don't have a synchronisation signal

If you have selected the option that you don't have a sync signal, then AAA will automatically try to synchronise your data by estimating the timings. **This will only happen for new recordings that you make after you have changed the setting: old recordings will not be automatically fixed**. For new recordings, you don't have to change these settings unless you think AAA's estimations are bad.

<details><summary><img src=
"https://github.com/user-attachments/assets/17e528b3-e6e7-43f0-a00d-153dfe32214f"
></summary><sup>
An easy way to know how synchronised audio and ultrasound are is to look at lingual plosives such as /k/, /t/ and /q/. At the release, does the tongue movement coincide with the sound?
</sup></details>

Fixing a recording that is not properly synchronised involves 2 steps:
* Tell AAA to evenly space the ultrasound images at equal intervals so it matches the rate at which the ultrasound system recorded them.
* Move all ultrasound images left or right so they align with the audio.

**First, tell AAA what at what frequency your ultrasound system produces images. This lets AAA know how far apart to space the ultrasound images**.

You can change the frame rate number to the number of frames per second that the ultrasound system records (ie. the sample rate in hertz). You can also click `Detect rate from current recording` to set the frame rate number to the _average_ frame rate in your current recording.

_In AAA version 221.5.1 to version 221.3.9:_
<br>![image](https://github.com/user-attachments/assets/e04fcf62-5dee-4660-8f2e-6dfcd7d40b94)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/1ddae9cf-772c-4869-825c-76e4129f7b8c)

**Next, shift/offset all the ultrasound frames left or right relative to the start of the audio**.
<br>The offset might need to be individually adjusted for each recording you make. Without a synchronisation signal, it's possible for the computer to cause slight delays in when each kind of data gets recorded. This will be different for different computers, but it's likely to be approximately between 100 to 200 milliseconds. 

**It is recommended that you test it at the start of every day that you plan to record, and set the shift/offset accordingly. Every new recording you make for the rest of the day will then use that offset.**

_In AAA version 221.5.1 to version 221.3.9:_
<br>![image](https://github.com/user-attachments/assets/626b6eb1-105e-481c-874b-4ef87ce53376)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/543c2fab-2176-4af9-af8b-7cfb8c8deb83)

