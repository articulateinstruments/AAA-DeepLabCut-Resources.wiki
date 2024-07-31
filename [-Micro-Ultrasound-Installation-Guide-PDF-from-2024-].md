# This is documentation from 2024. 
### We are working to provide as much help as possible here on this Wiki, but it's not finished yet. 
### This PDF documentation is here to help you with anything you can't find on this Wiki.
## Click on the image below to read the documentation.

| [![image](https://github.com/user-attachments/assets/a8992c8c-6a68-4f64-8216-a88d91436aa3)](Manuals/Installation_Micro_Ultrasound_system.pdf) |
| --- |

<details><summary></summary>

Copyright  2024 Articulate Instruments Ltd 1

# Connecting the Micro system


```
Copyright  2024 Articulate Instruments Ltd 2
```
```
Red AAA license key and AAA installation flashdrive
```
Figure 1: Cable connections for the Micro research system: A. Rode SmartLav+ Microphone; B.
Focusrite Scarlett Solo Pre-amplifier/Soundcard; C. Rode VXLR; D. Rode SC3 TRRS to TRS adapter; E.
¼” jack plug to phono cable; F. BNC to phono adapter; G. BNC to SMA cable; H. Micro ultrasound; I.
Pulse Stretch Unit; J Connect active speaker to rear phono/RCA sockets; K. Female-female mini-jack
adapter; L. Speaker (NOT SUPPLIED)

## B

## A

## C

## D

## E

## F

## G

## H

## I

## J

## K

## L

## To PC


```
Copyright  2024 Articulate Instruments Ltd 3
```
### 1 Installing the Micro system

1. You will need 4 free USB sockets on your PC. A USB hub can be used if there are fewer
    free sockets but the Micro usb should be connected directly and not through a hub.
2. Install the Telemed Drivers and Telemed Echowave II 32-bit software onto the Target PC.
    This will be done automatically by the AAA installation if you run it as Administrator and
    select the option as guided. Only the MicrUS (or Echoblaster128 if you have it) are
    required. These installation files can also be found on the USB flash drive in the
    ultrasound box.
3. If connected to USB3 then skip this step. Otherwise if connected via USB2 then connect
    the power supply provided to the Micro but don’t switch it on. [This is a medical grade
    power supply. No other 5V dc supplies should be used.]
4. Connect the USB lead from the Micro rear panel to the PC. (Don’t use the short power-
    only length of the cable).
5. Connect a probe to the front panel of the Micro and if Step 3 was required then switch
    on the power to the Micro
6. Run the Telemed Echowave II software as administrator and verify that you get an
    image. If not then try loading the drivers again. Note: it must be the 32-bit version and
    not the 64-bit version.
7. Close the Echowave II software.
8. Run AAA as an ordinary user.

### 2 Connecting the audio

AAA automatically synchronises the recorded images with the acoustic speech signal. It does this by
recording a stereo audio signal with a line level microphone signal on one channel and a “frame
strobe” signal on the other channel. The “frame strobe” signal comes from the rightmost gold
connector on the rear of the Micro. The pulses are only a few nanoseconds long so they need to be
“stretched” to a few milliseconds in order for a soundcard to be able to see them. This is what the
PStretch unit does. The PStretch output sync signal is at line level so the microphone signal must be
amplified to line level also. You need to provide a microphone and mic pre-amp for this purpose. The
amplified microphone signal and the stretched “frame strobe” signal can then be connected to the
stereo line level inputs of an audio capture card (soundcard).

1. Install the Focusrite Scarlett Solo II drivers on your PC. These can be downloaded from the
    Focusrite website. [IMPORTANT: There are Gen 2, 3 and 4 versions of the Scarlett solo
    drivers and the matching one for your model MUST be used]
    https://downloads.focusrite.com/focusrite

```
Gen 2 Scarlett Solo
```

```
Copyright  2024 Articulate Instruments Ltd 4
```
```
Gen 3 Scarlett Solo
```
2. Use the short 20cm BNC to SMA cable to connect the “frame strobe” output on the rear of
    the Micro to the BNC IN on the Pstretch. Connect the Jack-phono cable (figure 1E) so one of
    the leads goes from the OUT on the Pstretch to the channel 2 input on the Focusrite Scarlett
    Solo provided. (you may also use your own PC soundcard and pre-amp instead if you wish).
3. Connect the PStretch USB lead to a USB socket on the PC. (This is used only to power the
    PStretch).
4. Connect the Focusrite USB output to a USB input on your PC.

### Press the button to switch ON the 48V phantom power. Red light

### must be ON to power the SmartLav+. (Gen2 The button is the light,

### Gen3 The 48V text is the light). 48V phantom power is converted to lower level


```
Copyright  2024 Articulate Instruments Ltd 5
```
#### consumer phantom power by the VXLR+ adapter which then powers the Rode SmartLav+

### when the SC3 adapter cable is used.

### IMPORTANT: Active speakers must be connected to Scarlett Solo,

### “Direct Monitor” should be OFF and the Scarlett must be selected in

### Windows sound manager for playback as well as recording. If the PC

#### soundcard is used for playback during recording then this will result in dropped audio

#### samples while Windows switches from recording with the Scarlett to playing back with the

#### onboard soundcard. This makes automatic synchronisation impossible.

### 3 Installing and configuring the AAA software.

1. Run the AAA software installer.[Check the website to make sure you have the latest revision.
    See Video Tutorial 1 at [http://www.articulateinstruments.com/downloads](http://www.articulateinstruments.com/downloads) for more information on
    the installation process.
2. Connect the RED USB KEY to the PC. (Note: If you are using a USB hub then connect the USB
    key and the PStretch to the hub along with the Audio capture card if necessary.
3. Run the AAA app. The default window has an ultrasonic display in the bottom right of the
    application. If this is blank, right-click on the blank display and select “Ultrasonic setup...” In
    the setup dialogue, select the EchoB&Micro submenu and the “Scanning” tab. The live
    display should appear in on the left of the dialogue if the Micro system is connected.

```
Ultrasonic dialogue Settings:
```
```
Set Depth and Field of View to your preference. The smaller these parameters, the faster the
frame rate.
```
```
Set power to minimum acceptable value and gain to maximum [Power should be minimised to
reduce the exposure to ultrasound]
```

```
Copyright  2024 Articulate Instruments Ltd 6
```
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

Right click on the ultrasonic display and select the “ultrasonic setup” menu and the “Display
options + live tracker...” submenu.

Brightness and contrast sliders are self explanatory. The “enhance contrast” control changes the
relative gain close to the probe and at depth. Setting this slider towards “far” increases the gain
at depth making the tongue contour brighter with respect to the submental muscle tissue near
the probe. Most often this control should be set somewhere in the range between “flat” and
“far” to compensate for the natural attenuation of ultrasound strength at depth. Setting this
control towards near is generally not useful but is included for completeness. [Note: because the
Micro system stores raw ultrasound data, brightness and contrast are a post processing stage
and settings chosen while recording can be changed when later viewing recorded data. These
settings do not currently affect the performance of the edge detection software.

The “ **Draw ultrasound faster** ” option ignores the brightness and contrast settings and displays
images transmitted from the scanner rather than reconstructing images from the raw data. This


```
Copyright  2024 Articulate Instruments Ltd 7
```
```
option also enables speckle reduction. DO NOT USE Dynamic resolution, this feature will be
disabled in future versions.
```
### 4 Audio software configuration

1. In AAA, Select the “Options| Audio” menu item to bring up the Audio dialogue.
2. Select “Stereo”
3. Select the “Focusrite USB” from the options in the dropdown box (highlighted blue in
    the figure below)
4. You should now see two live traces moving across the application display. The bottom
    trace should have a series of pulses (if the Micro is frozen you will need to click on the
    ultrasonic display to unfreeze it before the pulses will appear. The top trace should
    respond to the microphone.

```
If the Recording level is too quiet then you may need to adjust it using the Windows Control
panel Sound application. Use the Windows audio setup ( Under Control panel | Sounds ) and
click on Speakers and set to Focusrite so that playback comes from the speaker phono sockets
on the rear of the Scarlett Solo. DO NOT use the built-in soundcard for playback during
```

```
Copyright  2024 Articulate Instruments Ltd 8
```
```
recording as this will cause recording frames to be dropped.
```
### 5 Checking the Micro audio synchronisation settings.

```
Synchronisation is automatic but the channel on which the frame sync signal appears and the
threshold level need to be set manually. By default the sync channel is channel two and the
threshold is set to 6000 which should work if the pulses are easily visible in the audio display.
```
```
So, typically, no changes to the settings will be required. If you need to change the settings use
the ultrasonic dialogue ( right-click on ultrasonic display)
```
1. Select the Options submenu and the “Sync Recording” sub tab.
2. Set the channel to the channel on which the frame sync pulses appear.
3. Set the threshold. The value can be in the range 1-32,000 where 32,000 is full scale. Usually
    any value in the range 1000-10000 is appropriate. If for any reason the sync signal is very
    quiet you may need to set a lower level.


```
Copyright  2024 Articulate Instruments Ltd 9
```
```
[Note: synchronisation is not done during recording; it is done when the recording is first
reviewed. So if you record on one machine and analyse on a second PC then make sure the
Storing settings are appropriate on that machine too.]
```
### 6 Connecting Video and Micro system for simultaneous recording.

```
It is possible to configure the ultrasound + camera video in two ways.
```
1. so that the video sync signal is recorded on the microphone channel (channel 1) or
2. so that the video sync signal is recorded on the same channel as the ultrasonic sync signal
    (Channel 2).

```
Option 1 is simplest but adds noise onto the speech recording which is undesirable. The
SyncBrightUp (SBU) unit interrogates the video signal to extract the vertical sync pulses. An
unwanted side effect of this process is the leaking of video noise onto the audio side of the unit.
This noise will appear on the audio channel to which it is connected.
```
```
Option 2 preserves the speech audio quality but complicates the synchronisation process. This is
now the preferred option because of the audio quality.
```

```
Copyright  2024 Articulate Instruments Ltd 10
```
### 7 Configuring the video sync signal on same channel as ultrasonic

### sync signal (channel 2) - Recommended

```
For this configuration the SyncBrightUp unit has to be inserted between the PStretch unit output
and the amplifier input.
```
```
All connections for Micro and video camera setup. A. Camera and bracket; B. SyncBrightUp Unit;
C. DFG2USB video capture unit; D. Scarlett Solo amplifier/soundcard; E. Micro Ultrasound; F.
Pulse Stretch Unit; G. USB3 hub (not supplied); H. PC
```
## A

## B

## C

## D

## E

## F

## G

## H


```
Copyright  2024 Articulate Instruments Ltd 11
```
SyncBrightup and video card connections: A. USB direct to laptop; B. Phono-phono cable
between DFG2USB and Sync BrightUp output; C. 3.5mm jack-6mm jack adapter; D. 3.5mm jack
to 3.5mm jack stereo cable connected to VXLR connected to microphone input of Scarlett Solo;
other end of stereo 3.5mm - 3.5mm jack cable “To PC mic/line”; E. PStretch output connected
with white phono of twin phono – 3.5mm jack cable to “In mic/line”; F. stereo 3.5mm-twin
phono cable from “To PC speaker” to Scarlett soundcard output; G. BNC video cable from
camera; H. with 3.5mm jack-3.5mm jack cable, connect speaker to hear beep and audio
prompts; J female-female 3.5mm jack adapter.

## A

## B

## B

## D

## C

## E

## F

## G

## E

## F

## D

## H

## H

## J


```
Copyright  2024 Articulate Instruments Ltd 12
```
Camera connections. A. Camera power lead; B. Camera signal lead; C. Output to video capture
card; D. BNC to Phono adapter; E Micro camera and bracket; F. 5V dc power adapter.

USB2/3 hub. A. Pulse Stretch USB (power) cable; Scarlett Solo USB; AAA USB license key; To PC

## A

## B

## A

## B

## C

## E

## F

## A

## B C^

## D

## D


```
Copyright  2024 Articulate Instruments Ltd 13
```
A USB hub may be required if the PC does not have enough ports. Connect the Micro **directly** to
the PC port. Connect the video **directly** to the PC. Other USB connections including the Scarlett
Solo can be made via a USB2 or USB3 hub if it is capable of supplying sufficient power.

Points to note:

Note: The PC Speaker output volume should be at least 40% to trigger the SyncBrightup.

**Once everything is connected and powered**

Make a recording and observe the power LED on the SyncBrightUp. It should flash blue in
response to the beep (or any loud audio ). The Windows playback/speaker/headphone level
should be at least 40% to trigger the SBU.

The “monitor” dial on the front of the focusrite solo also controls the

The video trigger signal should appear at the start of channel 2 (ultrasonic sync channel). See
Screenshot below.

In the AAA software, set it to delay the start of the ultrasonic recording for 800ms. This allows
the video sync to be recorded without overlapping with the ultrasonic sync. To do this

```
Set monitor dial to 2’oclock
```

```
Copyright  2024 Articulate Instruments Ltd 14
```
1. right-click on the ultrasonic display and select the ultrasonic setup| EchoB & Micro... option
2. Check the “delay acq.” Box and set the time to 800ms or longer

Take care that participants don’t talk until the ultrasound recording starts (1 second after the
beep).

To ensure the ultrasonic signal is synchronised correctly, AAA must be set to ignore the first
500ms of audio data (the part of the signal where the video sync will appear). To do this


```
Copyright  2024 Articulate Instruments Ltd 15
```
1. right-click on the ultrasonic display and select the ultrasonic setup| Sync recording... option
2. Type 700 in the box marked “Ignore the first “ ...

```
Note: Do not make this time as long as the ultrasonic delay because it important for the sync
process to observe the first ultrasonic sync pulse. To check whether the sync process is
```

```
Copyright  2024 Articulate Instruments Ltd 16
```
```
working correctly observe whether the ultrasonic frames line up with the ultrasonic sync
pulses. If they do not, then adjust the period to ignore and click the “sync” button.
```
```
The signal should look like the recording below.
```
### 8 Troubleshooting

Q: The red AAA license key is not working. There is no light showing inside it even after the drivers
have been installed.

A: If the light is not visible in the USB license key then the drivers are not active. If AAA is running
under Windows 10 or 11 then it is necessary to switch off core memory integrity to enable the
drivers to work. https://support.microsoft.com/en-us/windows/device-protection-in-windows-
security-afa11526-de57-b1c5-599f-3a4c6a61c5e

You can also try re-installing the drivers using the setupdrv.exe app in the C:\AAA folder or available
here:
https://www.dropbox.com/scl/fi/0x2pv7lewr11icf6s0p4m/setupdrv.exe?rlkey=bafwohb68yuz9q
bplc4eux&dl=

Q: The Freeze symbol stays on when I press record.

A: If Windows threat detection software is running which scans files as they are created then this can
cause a delay of several seconds between clicking record and the recording actually starting. Make
sure threat detection software settings for live scanning are switched off.

Q; Error when opening a recording.

A: If a recording is stopped before ultrasonic data has been recorded then AAA will give an error due
to there being no ultrasonic data. Errors in saving data can also occur if continuous synchronization


```
Copyright  2024 Articulate Instruments Ltd 17
```
of folders to a cloud or network service are applied to the location where AAA is saving project data.
Switch off dynamic cloud synchronisation.

Q: I can’t see a video sync signal on audio channel 2

A: Make sure the SyncBrightUp is set to “line” not ”mic”.

Check that the Windows audio is set to 50% and that the “Monitor” dial on the Scarlett Solo is set to
2 o’clock. Both of these settings control the volume of the speaker output and this volume must be
sufficient to trigger the SyncBrightUp unit. Note that if the volume is too loud then the SyncBrightUp
may trigger twice. Turn down the volume if this happens. Double trigger will make automatic
synchronisation difficult.

_Avoid double trigger of Video sync by reducing speaker volume._

Q: The live audio signal does not appear in the waveform display when preparing to record

A: Make sure the correct Gen drivers for the focusrite Solo are installed. Either Gen 2 (systems
bought before 2020) or Gen 3 (systems bought 2020 onwards)

Q: A message “Sync signal is missing” appears when recording.

A: This occurs because the ultrasound sync pulses cannot be detected. Potential reasons are: 1. The
internal soundcard has been selected as the recording device instead of the Focusrite Scarlett
external soundcard. Solution: Go to Windows Sound Setttings and select the Focusrite as the
recording AND playback device. 2: The wrong channel has been selected in the Sync dialogue.
Solution: Right-click on ultrasound image and select the Sync dialogue from the popup menu. Then
check the Channel setting matches the channel the pulses are recorded on. 3: The amplitude of the
ultrasound sync pulses is too low. Solution: Turn up the gain control for the sync signal on the
external soundcard (Focusrite). Alternatively, lower the Threshold setting in the sync dialog but
beware that if the sync signal amplitude is too low then background noise may interfere with
accurate pulse detection.

Revision History

```
REVISION REVISION COMMENTS ISSUE DATE
```

```
Copyright  2024 Articulate Instruments Ltd 18
```
1 Initial release 26.05.

(^2) Section 2 Phantom power instruction added Section 3

#### Brightness/contrast dialog changed.

##### 07.08.

3 Section 3 Ultrasonic dialog image updated 01.05.
4 Section 2 Instruction to ensure Windows sound output set to
Scarlet solo

##### 11.07.

5 Page 1 image updated to include UltraFit headset
Section 1 Smartlav Microphone photo replaces old microphone

##### 12.10.

6 Section 6 to ensure Windows sound output set to Scarlet solo 09.04.
7 Section 7 added recommended new video+US configuration 02.10.
8 Section 2 A dd description of Gen 3 Scarlett solo
Section 6 and Section 7 Update instructions and images to
include camera arm to UltraFit version
Extend section 8 Troubleshooting

##### 30.01.

9 Section 7: Added Monitor dial instruction 04.06.


