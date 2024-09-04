# Diagrams of correct setup
## <details><summary>Click here if you have Ultrasound + Audio + PStretch</summary><img src="https://github.com/user-attachments/assets/35444c02-f9c1-4927-b325-cda1deed652a"></details>
## <details><summary>Click here if you have Ultrasound + Audio + PStretch + Video + SyncBrightUp</summary><img src="https://github.com/user-attachments/assets/b6b1127a-3357-4f18-89f9-ab68b1afeea8"></details>

<details><summary><img src="https://github.com/user-attachments/assets/2e602b9b-fe14-41e0-a8dd-0328d9515fd5"></summary><sup>Click on the headings above to see a diagram of correct hardware setup!</sup></details>



<p style="position: relative;">
  <img src="https://github.com/user-attachments/assets/35444c02-f9c1-4927-b325-cda1deed652a">
  <a style="position: absolute; top: 0%; left: 0%; width: 50%; height: 50%" href="https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-set-up-your-hardware-correctly"></a>
</p>

***
# Installing the Micro ultrasound system

![image](https://github.com/user-attachments/assets/ed8d2d4b-3469-4adb-a553-c4d832132691)
![image](https://github.com/user-attachments/assets/0e4dba45-6d5d-4d3c-ba58-ebe1ebd4d85b)
<details><summary><img src=
"https://github.com/user-attachments/assets/c8081cdb-86d2-4950-9ec3-548b799ea8ae"
></summary><sup>
Rode SmartLav+ Microphone. Focusrite Scarlett Solo Pre-amplifier/Soundcard. Rode VXLR. Rode SC3 TRRS to TRS adapter. ¼” jack plug to phono cable. BNC to phono adapter. BNC to SMA cable. Micro ultrasound. Pulse Stretch Unit (also known as a PStretch). Connect active speaker to rear phono/RCA sockets. Female-female mini-jack adapter. Speaker (NOT SUPPLIED). Ultrasound Probe (also known as a Transducer).
</sup></details>


> [Your Micro ultrasound system is ![image](https://github.com/user-attachments/assets/76c89d21-cf88-4fa3-97c8-d32be3e3e8cb) in the diagram.](#installing-the-Micro-ultrasound-system)

***
1. **Install the Telemed Drivers and Telemed Echowave II software onto your PC**. 

   You can get the right versions on the USB drive that came in your ultrasound box. 

   You can also get them at http://materials.articulateinstruments.com/EchoB-Micro-SonoSpeech/

***
_(If your computer has USB3 ports then skip to step 3, below)_ 

2. If your computer has USB2 ports then **connect the power supply provided to the Micro ultrasound system but don’t switch it on**. 

<details><summary><img src="https://github.com/user-attachments/assets/8a8281ea-cd78-4039-a1c6-500ecd1aaaaa"></summary><sup>Your Micro is provided with a medical grade power supply. Do not use any other supply!</sup></details>


***
3. **Connect the Micro to the PC using the USB lead provided**. 

   It must go straight into the PC or into a USB-C hub. 

   Do **not** plug it into a hub that connects to the PC using USB-A.

   Do **not** use the short power-only length of the cable.

***
4. **Connect an ultrasound probe to the front panel of the Micro**. 

   ([this is ![image](https://github.com/user-attachments/assets/89d336a6-2932-4193-9b27-5699d06c0a90) in the diagram](#installing-the-Micro-ultrasound-system))

   If Step 2 was required then switch on the power to the Micro.

***
5. **Run the Telemed Echowave II software as administrator**. 

   **You should see a live image from the ultrasound probe**. 

   If not then try loading the drivers again.

***
6. **Close the Echowave II software**.

***
7. Run AAA.

***
All the above setup steps only need to be done once. If you now see a live image from the ultrasound probe in AAA then setup of your ultrasound system is complete!

From now on, you only need to run AAA.

***
# Connecting the Audio

1. **Install the Focusrite Scarlett Solo drivers**.

   You can get the latest version from the [Focusrite website](https://downloads.focusrite.com/focusrite).

   Make sure you use the drivers for the Generation that matches your Scarlett Solo.

![image](https://github.com/user-attachments/assets/dbb99d4c-59f0-4cdd-b974-6d4a29701dea)
> Gen. **2** Scarlett Solo _(above)_

![image](https://github.com/user-attachments/assets/28f8750d-eecf-463b-8886-760074706dc3)
> Gen. **3** Scarlett Solo _(above)_

***
2. **Connect the "Frame Strobe" port on the Micro to the "Sync IN" plug on the PStretch**, using the BNC to SMA cable. [This is part ![image](https://github.com/user-attachments/assets/9dd0f7e6-3d37-43e8-a124-722cf9329eba) in the diagram.](#installing-the-Micro-ultrasound-system)

***
3. **Connect the PStretch "OUT Sync" port to the Focusrite Scarlett Solo's channel 2** using the ¼" Jack-Phono cable and the BNC-Phono adapter. 
[This uses parts ![image](https://github.com/user-attachments/assets/63ff93b3-01fb-43b4-a58f-b3f3f22d8307) and ![image](https://github.com/user-attachments/assets/1fa85df9-6410-4baf-ab48-de10523556fc) in the diagram.](#installing-the-Micro-ultrasound-system)

![image](https://github.com/user-attachments/assets/54831e26-38ad-40b2-a893-5872e92354d2)

***
4. **Connect the PStretch to your PC** using the black cable that comes out of the PStretch.
(This is only used to provide power.)

***
5. **Turn on the 48V Phantom Power by pressing the “**48V**” button below the left dial on the Focusrite**.

   It should light up red when successfully switched on.

<details><summary><img src=
"https://github.com/user-attachments/assets/2030de45-6543-44b2-a674-2cbad85b2962"
></summary><sup>
This should be red
</sup></details>

***
6. **Connect some speakers to the Focusrite using the Line Outputs on the back**. 

   You may need to buy speakers if you do not have any. 

![image](https://github.com/user-attachments/assets/11265b20-7876-4cc0-8a8a-3587cec11fa6)

   > _(Unfortunately we can't sell speakers to customers outside the UK because of laws about batteries in airplanes.)_

***
7. **On the Focusrite, set Direct Monitor to OFF**.

![image](https://github.com/user-attachments/assets/bdd614ef-2d31-495b-ac85-460bfcce62d4)

***
8. **On your PC, set the playback device to** “**Scarlett Solo**”.

   In Windows 10, you can do this by opening the Start Menu and searching for “Sound output device properties”. Use the drop-down menu at the top to choose the “Scarlett Solo”.

<details><summary><img src=
"https://github.com/user-attachments/assets/e9fc3b57-6700-4e80-bb44-d093f8b49ad5" width="800"
></summary><sup>
You must use an external soundcard such as the Focusrite Scarlett Solo. 
If you use your PC’s internal soundcard then AAA cannot synchronise any data recorded like that. It causes dropped audio samples while Windows switches from recording with the Scarlett to playing back with the onboard soundcard.
</sup></details>


<details><summary><img src=
"https://github.com/user-attachments/assets/735044df-a4cb-4599-9d63-fa40ea117b9b" width="800"
></summary><sup>
When AAA records data it automatically synchronises it with the recorded audio. It records a line-level microphone signal on one audio channel and an ultrasound synchronisation signal on the other channel. The sync signal (aka. “frame strobe” signal) comes from the rightmost gold connector on the rear of the Micro. 
You need a Pulse Stretch (aka. "PStretch") or else your PC can't see the sync signal. 
The PStretch output signal is line level audio, so you must amplify the microphone signal to line level. You must provide a microphone and pre-amp to do this. 
You also need an audio capture card (a soundcard). You must connect the amplified microphone signal and the stretched “frame strobe” signal to the stereo line-level inputs on it.
The VXLR adapter converts the Focusrite Scarlett Solo’s 48V phantom power to lower level consumer phantom power. This powers the Rode SmartLav+ when the SC3 adapter cable is used.
</sup></details>

<details><summary><img src=
"https://github.com/user-attachments/assets/7a2fec0a-d632-4af9-81c6-ecc27e7675e8" width="800"
></summary><sup>
If you don’t want to use the Focusrite, you can use your own soundcard and pre-amp instead.
However, if you use your own hardware then we may not be able to help you if you have problems.
</sup></details>

***
## For further help, you can [read more about setting up your hardware by clicking here](https://www.dropbox.com/scl/fi/rzlnhr9133nejjz9cf7uc/Installation-manual-for-Micro-Ultrasound-system-Rev-8.pdf?rlkey=y2ubi3kjq7jeiwcb2qhcdh9a2&dl=0).