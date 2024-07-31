# This is documentation from 2002. 
### We are working to provide as much help as possible here on this Wiki, but it's not finished yet. 
### This PDF documentation is here to help you with anything you can't find on this Wiki.
## Click on the image below to read the documentation.

| [![image](https://github.com/user-attachments/assets/caf9746e-8e31-41f7-96e0-46a601373ac7)](Manuals/Manual_Import_v1_1.pdf) |
| --- |

<details><summary></summary>

Copyright  2002 Articulate Instruments Ltd^1

Import

```
TM
```
User Guide

### Version 1.

```
Converts EPG3 wav, ann and epg files for analysis with Articulate
AssistantTM
```
Information in this document is subject to change without notice and does not
represent a commitment on the part of Articulate Instruments Ltd. The
software described in this document is furnished under a license agreement
and may be used and copied only in accordance with the terms of the license
agreement. It is against the law to copy the software on any other medium
except as specifically allowed in the license agreement. The licensee may
make one copy of the software for backup purposes. No part of this manual
may be reproduced or transmitted in any form or by any means, electronic or
mechanical, including photocopying and recording, for any purpose without
the written permission of Articulate Instruments Ltd.


- Copyright  2002 Articulate Instruments Ltd
- 1 Overview ....................................................................................................
   - Registration ...................................................................................................
- 2 Quick batch conversion of old EPG data....................................................
   - Create a new client .......................................................................................
   - Find and open old files ..................................................................................
   - Choose options for fast conversion. ..............................................................
   - Result............................................................................................................


Copyright  2002 Articulate Instruments Ltd^3

## 1 Overview ....................................................................................................

EPG files read and stored by the new WinEPGTM software (Articulate
AssistantTM) are stored in the same file format as old EPG3 files. However, the
new system organises files by Client( or Subject) name. There is a need for a
simple utility to rename the files and put them where they can be found by
Articulate AssistantTM. The import program fulfils this role. In addition it
converts the old style EPG3 *.wav files into bona fide Windows *.wav format
and performs a similar renaming function. It also converts EPG3 annotation
files into text files, which are read by Articulate AssistantTM.

### Registration ...................................................................................................

Make sure that Articulate AssistantTM is installed and registered on the PC. If

## 2 Quick batch conversion of old EPG data....................................................

The quickest route to converting lots of files is as follows.

### Create a new client .......................................................................................

It makes sense to create a new client for each new speaker in your old data
set but if you’re really short of time or the dataset isn’t organised by subject
then you can dump all of the files into one client (possibly giving the client the
name of the dataset).
To create a new client: Click on menu option File|New Client... The minimum
information you require to enter is a Family Name.

### Find and open old files ..................................................................................

- Click on File|Open All... and use the dialogue to search through your
    folders for the old data files.
- Select all the files that you want to convert for this client and
- Click the Open button.


Copyright  2002 Articulate Instruments Ltd^4

### Choose options for fast conversion. ..............................................................

When you have opened the files the following Dialogue box will appear.

- Select the Save File Option “Save with word as Filename”
- Select the “Don’t ask me again during this list” option
- Click the OK Save button

### Result............................................................................................................

The Import program will load every file (looking for EPG, Wav and Ann
versions) and convert them one at a time. You will see every set of files being
loaded as it goes. I.e. you will see a waveform, EPG palates and annotation
data if they can be found in the source directory.

To analyse the data you’ve just converted.

- Run Articulate AssistantTM
- Open the client you’ve just created data for. (The name you typed into
    the New Client Dialogue will appear in the list of clients in Articulate
    AssistantTM Open Client Dialogue.)


Copyright  2002 Articulate Instruments Ltd^5

- The data should be visible in the prompt list. If you can’t see the files
    immediately, try scrolling down the list. It is probably better to set the
    prompt list box to show only recorded files (right click in the prompt list
    box for this option)



