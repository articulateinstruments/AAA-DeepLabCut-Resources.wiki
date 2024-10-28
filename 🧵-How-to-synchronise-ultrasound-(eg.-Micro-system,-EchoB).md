_Throughout AAA and this documentation, the term "sync" is used as a short way of writing "synchronisation"._

AAA synchronises recordings using an electronic signal that is created by your ultrasound system which is received by your computer as sound on one of your microphone audio channels. AAA listens to this electronic audio signal and uses it to place each ultrasound frame at the exact time the ultrasound machine recorded it. This process requires the Pulse Stretch ("PStretch"), which is a device made by us at Articulate Instruments that converts the ultrasound machine's signal into a format that AAA can understand.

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
3. **Right-click on the ultrasound image and then click `Ultrasonic Setup` → `Sync Recording...`**

   ![7rvOKdpH1FohRenb](https://github.com/user-attachments/assets/2a26862f-e135-40d6-aa33-a54cbf4b64be)

   The _Sync Recording_ dialog provides options that control how AAA synchronises new recordings and existing recordings.

   ![image](https://github.com/user-attachments/assets/88c83052-352f-4d34-a62e-54b899a9def2)

Each control is explained in detail below.

***
### Which audio channel is the sync signal on? 

The audio channel that the sync signal appears on is determined by how you connected your hardware. If you did it correctly according to the [hardware setup guide](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-set-up-your-hardware-correctly), then it should be on Channel 2.

_In the latest version of AAA:_
<br>![image](https://github.com/user-attachments/assets/325e7635-2e8d-43ee-ba75-9bdcc680b2d0)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/2c60880c-d337-49eb-b1e3-c4736ecac24b)

***
### How loud is each of the sync pulses? 

Any pulse smaller than this height is assumed to be noise and is discarded. The height of your sync pulses is controlled by the Gain dial on your Focusrite soundcard for the audio channel that the PStretch is connected to. 

The height of a sync pulse in AAA is not measured with any units, so please experiment with different values to find what works for you. If your Gain is as high as possible without clipping then a threshold of 4000 should work well.

_In the latest version of AAA:_
<br>![image](https://github.com/user-attachments/assets/015f9edc-0e51-43cb-80a4-2b11dc8cfbc7)

_In AAA version 221.3.8 and earlier:_
<br>![image](https://github.com/user-attachments/assets/333e59fe-89df-4d3e-aac1-83969684177a)
   


