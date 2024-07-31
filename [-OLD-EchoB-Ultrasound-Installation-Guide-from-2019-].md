# This is old out-of-date documentation from 2019. 
### We are working to make modern up-to-date documentation, but it's not complete yet. 
### This old documentation is provided to help you until the new documentation is ready.
## Click on the image below to read the documentation.

| [![Installation_EchoB_Ultrasound_system](https://github.com/user-attachments/assets/31bc88c5-2850-4e0f-a541-7914a782d68d)](Manuals/Installation_EchoB_Ultrasound_system.pdf) |
| --- |



<details><summary></summary>

Copyright  2019 Articulate Instruments Ltd 1

# Connecting the EchoB system

```
Red AAA license key and AAA installation flashdrive
```

```
Copyright  2019 Articulate Instruments Ltd 2
```
```
Figure 1: Cable connections for the EchoB research system: A. Audio Technica Microphone ART3350;
B. Focusrite Scarlett Solo Pre-amplifier/Soundcard; C. XLR plug to ¼” jack socket cable; D. Mono
3.5mm jack to ¼” jack adapter; E. ¼” jack plug to phono cable; F. BNC to phono adapter; G. BNC to
SMA cable; H. EchoB ultrasound; I. Pulse Stretch Unit; j. Medical power supply
```
### Installing the EchoB system

1. You will need 4 free USB sockets on your PC. A USB hub can be used if there are fewer
    free sockets but the EchoB usb cable should be connected directly and not through a
    hub.


```
Copyright  2019 Articulate Instruments Ltd 3
```
2. Install the Telemed Drivers and Telemed Echowave II software onto the Target PC. You
    will find the latest driver and EchowaveII installers at
    [http://materials.articulateinstruments.com/EchoB-Micro-SonoSpeech/](http://materials.articulateinstruments.com/EchoB-Micro-SonoSpeech/)
3. These installation files may also be found on the USB flash drive in the ultrasound box.
4. Connect the power supply provided to the EchoB but don’t switch it on. [This is a
    medical grade power supply. No other 12V dc supplies should be used.]
5. Connect the USB lead from the EchoB rear panel to the PC. (Don’t use the short power-
    only length of the cable).
6. Connect a probe to the front panel of the EchoB and then switch on the power to the
    EchoB
7. Run the Telemed Echowave II software and verify that you get an image. If not then try
    loading the drivers again.
8. Close the Echowave II software.

### Connecting the audio

AAA automatically synchronises the recorded images with the acoustic speech signal. It does this by
recording a stereo audio signal with a line level microphone signal on one channel and a “frame
strobe” signal on the other channel. The “frame strobe” signal comes from the topmost gold
connector on the rear of the EchoB. The pulses are only a few nanoseconds long so they need to be
“stretched” to a few milliseconds in order for a soundcard to be able to see them. This is what the
PStretch unit does. The Pstretch output sync signal is at line level so the microphone signal must be
amplified to line level also. You need to provide a microphone and mic pre-amp for this purpose. The
amplified microphone signal and the stretched “frame strobe” signal can then be connected to the
stereo line level inputs of an audio capture card (soundcard).

1. Install the Focusrite Scarlett Solo II drivers on your PC. These can be downloaded from the
    Focusrite website.
2. Use the short 20cm BNC to SMA cable to connect the “frame strobe” output on the rear of
    the EchoB to the “BNC IN” on the Pstretch. Connect the Jack- phono cable so one of the
    leads goes from the OUT on the Pstretch to the channel 2 input on the Focusrite Scarlett
    Solo provided. (you may also use your own PC soundcard and pre-amp instead if you wish).
3. Connect the PStretch USB lead to a USB socket on the PC. (This is used only to power the
    PStretch).
4. Connect the Focusrite USB output to a USB input on your PC.


```
Copyright  2019 Articulate Instruments Ltd 4
```
### Red light must be ON. (The light is a button. Press it to switch ON

### the 48V phantom power. 48V phantom power is converted to lwer level consumer

#### phantom power by the VXLR adapter which then powers the Rode SmartLav+ when the SC

### adapter cable is used.

### IMPORTANT: Active speakers must be connected to Scarlett Solo,

### “Direct Monitor” should be OFF and the Scarlett should be selected

### in Windows sound manager for playback as well as recording. If the

#### PC soundcard is used for playback during recording then this will result in dropped audio

#### samples while Windows switches from recording with the Scarlett to playing back with the

#### onboard soundcard.

### Installing and configuring the AAA software.

1. Run the AAA software installer.[Check the website to make sure you have the latest revision.
    See Video Tutorial 1 at [http://www.articulateinstruments.com/downloads](http://www.articulateinstruments.com/downloads) for more information on
    the installation process.
2. Connect the RED USB KEY to the PC. (Note: If you are using a USB hub then connect the USB
    key and the PStretch to the hub along with the Audio capture card if necessary.
3. Run the AAA app. The default window has an ultrasonic display in the bottom right of the
    application. If this is blank, right-click on the blank display and select “Ultrasonic setup...” In
    the setup dialogue, select the EchoB&Micro submenu and the “Scanning” tab. The live
    display should appear in on the left of the dialogue if the EchoB system is connected.


```
Copyright  2019 Articulate Instruments Ltd 5
```
_Ultrasonic dialogue Settings:_

Set Depth and Field of View to your preference. The smaller these parameters, the faster the
frame rate.

Set power to minimum acceptable value and gain to maximum [Power should be minimised to
reduce the exposure to ultrasound]

Set Dynamic range to suit.

Set Frequency. For 5-8MHz probe set to 5 MHz as this will give the brightest image at depth. For
the 2-4MHz probe, you can trade off the brightness (2MHz brightest) for graininess.

Set “Freeze After” to automatically freeze the probe display a set time after last recording.
[Note: to reduce ultrasound exposure, always freeze the probe when not being used to record or
provide visual feedback. The freeze function is toggled by clicking anywhere on the ultrasonic
display.

Set “Line density” to low in order to get the highest frame rate. If set to medium, there will be
twice the number of scanlines and half the frame rate.

**Setting the Brightness and contrast**

Right click on the ultrasonic display and select the “ultrasonic setup” menu and the “Options”
submenu.


```
Copyright  2019 Articulate Instruments Ltd 6
```
Brightness and contrast sliders are self explanatory. The “enhance contrast” control changes the
relative gain close to the probe and at depth. Setting this slider towards “far” increases the gain
at depth making the tongue contour brighter with respect to the submental muscle tissue near
the probe. Most often this control should be set somewhere in the range between “flat” and
“far” to compensate for the natural attenuation of ultrasound strength at depth. Setting this
control towards near is generally not useful but is included for completeness. [Note: because the
EchoB system stores raw ultrasound data, brightness and contrast are a post processing stage
and settings chosen while recording can be changed when later viewing recorded data. These
settings do not currently affect the performance of the edge detection software

### Audio software configuration

1. In AAA, Select the “Options| Audio” menu item to bring up the Audio dialogue.
2. Select “Stereo”
3. Select the “Focusrite USB” from the options in the dropdown box (highlighted blue in
    the figure below)
4. You should now see two live traces moving across the application display. The bottom
    trace should have a series of pulses (if the EchoB is frozen you will need to click on the
    ultrasonic display to unfreeze it before the pulses will appear. The top trace should
    respond to the microphone.


```
Copyright  2019 Articulate Instruments Ltd 7
```
If the Recording level is too quiet then you may need to adjust it using the Windows Control
panel Sound application. Use the Windows audio setup ( Under Control panel | Sounds ) and
click on Speakers and set to Focusrite so that playback comes from The speaker phono sockets
on the rear of the Scarlett Solo. DO NOT use the built-in soundcard for playback during
recording as this may cause recording frames to be dropped.

### Checking the EchoB audio synchronisation settings.

Synchronisation is automatic but the channel on which the frame sync signal appears and the
threshold level need to be set manually. By default the sync channel is channel two and the
threshold is set to 6000 which should work if the pulses are easily visible in the audio display.


```
Copyright  2019 Articulate Instruments Ltd 8
```
So, typically, no changes to the settings will be required. If you need to change the settings use
the ultrasonic dialogue ( right-click on ultrasonic display)

1. Select the Options submenu and the “Sync Recording” sub tab.
2. Set the channel to the channel on which the frame sync pulses appear.
3. Set the threshold. The value can be in the range 1-32,000 where 32,000 is full scale. Usually
    any value in the range 1000-10000 is appropriate. If for any reason the sync signal is very
    quiet you may need to set a lower level.

[Note: synchronisation is not done during recording; it is done when the recording is first
reviewed. So if you record on one machine and analyse on a second PC then make sure the
Storing settings are appropriate on that machine too.]

### Connecting Video and EchoB system for simultaneous recording.

To do this the Syncbrightup unit has to be inserted between the microphone input and the
amplifier input.


```
Copyright  2019 Articulate Instruments Ltd 9
```
All connections for EchoB and video camera setup. A. Camera and bracket; B. SyncBrightUp
Unit; C. DFG2USB video capture unit; D. Scarlett Solo amplifier/soundcard; E. EchoB Ultrasound;
F. Pulse Stretch Unit; G. USB3 hub(not supplied); H. PC

SyncBrightup and video card connections: A. USB direct to laptop; B. Phono between DFG2USB
and Sync BrightUp output; C/D. 3.5mm jack to 3.5mm jack stereo cable connected to VXLR
connected to microphone input of Scarlett Solo; other end of stereo 3.5mm - 3.5mm jack cable
“To PC mic/line”; E. Rode smartlav+ connected to SC3 TRRS to TRS cable to “In mic/line”; F.

## A

## B

## C

## D

## E

## F

## G H C A B B

## D

## D

## E F

## G

## H


```
Copyright  2019 Articulate Instruments Ltd 10
```
stereo 3.5mm-twin phono cable from “To PC speaker” to Scarlett soundcard output; G. BNC
video cable from camera. H. Connect active speaker to hear beep and audio prompts.

Camera connections. A. Camera power lead; B. Camera signal lead; C. Output to video capture
card; D. BNC to Phono adapter; E Micro camera and bracket; F. 5V dc power adapter.

USB2/3 hub. A. Pulse Stretch USB (power) cable; Scarlett Solo USB; AAA USB license key; To PC

A USB hub may be required if the PC does not have enough ports. Connect the EchoB **directly** to
the PC port. Connect the video **directly** to the PC. Other USB connections including the Scarlett
Solo can be made via a USB2 or USB3 hub if it is capable of supplying sufficient power.

Points to note:

## A

## B

## A

## B

## C

## E

## F

## A

## B C

## D

## D


```
Copyright  2019 Articulate Instruments Ltd 11
```
Note 1: The video sync signal cannot be recorded on the same channel as the EchoB sync signal
because AAA would detect the video sync signal and assign ultrasound frames to any pulses it
finds within that signal.

Note 2: The PC Speaker output volume should be at least 40% to trigger the SyncBrightup.

**Once everything is connected and powered**

Make a recording and observe the power LED on the SyncBrightUp. It should flash blue in
response to the beep (or any loud audio ). Playback level should be at least 40% to trigger the
SBU.

The trigger signal should appear at the start of channel 1 ( microphone channel). See Screenshot
below.

Take care that participants don’t talk over the sync pulse at the start of the recording.


