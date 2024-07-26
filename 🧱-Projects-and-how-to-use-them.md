AAA does not use filenames to store recordings. Instead they are uniquely referenced within a database called a project by three pieces of information:
1. Client name
2. Prompt
3. Date/time of recording

A recording may consist of a collection of several data streams. For example a recording may consist of speech acoustics and ultrasonic data from the Micro. But a recording can also contain Splines generated from the ultrasound data, analysis values generated from the splines, annotation labels. All of these data streams are time-tagged and managed by the AAA software.

#### **You may wish to create one project per client/participant** so that each project is a manageable size or a group of clients can be stored in a project. 
This will allow comparisons to be performed between clients within the software but take care that the project does not become unmanageably large particularly in the time required to back It up. If your project does become larger than you would like, you can use the [copy project option](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B1-Create-Copy-Project) to transfer a subset of clients or recordings to another project. 

***
### Typical storage requirements 
| Data Type                     | Creation rate (per second) | Creation rate (per hour) |
| ----------------------------- | -------------------------- | ------------------------ |
| 22kHz 16-bit stereo audio 	| 0.09Mb/sec   	   	     | 317Mb/hr        	        |
| 44kHz 16-bit 4-channel audio 	| 0.35Mb/sec 	   	     | 1.27Gb/hr       	        |
| Micro ultrasonic data		| 5.85Mb/sec	   	     | 2.1Gb/hr       	        |
| Greyscale Video		| 9.2Mb/sec	   	     | 3.32Gb/hr      	        |
| 24bit Colour			| 27.6Mb/sec	   	     | 82.8GB/hr      	        |

***
### Create a new project
[Click here to read how to create a new project.](https://github.com/articulateinstruments/AAA-DeepLabCut-Resources/wiki/%F0%9F%A7%B5-How-to-record-data)

***
### Open an existing project
To open an existing project select the “File” menu and select Open project/client…

![image](https://github.com/user-attachments/assets/5ca48fbf-5b3e-4a0b-a799-851f534cc6c6)

1. If the project you are looking for is not in the current Projects Root then select ![image](https://github.com/user-attachments/assets/0b718e34-5e05-4935-94fd-e4e149728f95) to find the project folder or type the path into the "Projects Root" edit box.

2. Select a project from the list of available projects in the projects root. 

![image](https://github.com/user-attachments/assets/a961b6c1-12ab-4fa3-8b4b-0eda534dbcfc)

3. Select a client from the selected project and click ![image](https://github.com/user-attachments/assets/4ee50dfb-867f-45db-b0c2-bc11bea3fa3b).

![image](https://github.com/user-attachments/assets/53825f4a-2f12-4296-a35d-2c64353138e0)

***
### Copy recordings from one project to another 
It is possible to copy data from the currently open project to another project. The data can be appended to an existing project or a new project can be created specifically for the files to be copied. You may wish to do this to create a subset of data for a particular analysis or to allow a subset of data to be given to another researcher using AAA. 

1. Use “File | Open project/client…” dialogue to open the project and the client that you wish to copy data from.

2. Use the ‘File | Create/Amend Project…’ dialogue to select the project you want to copy the data to.   This can be a new project you create or an existing project you wish to add clients and recordings to.

3. Click the ![image](https://github.com/user-attachments/assets/ab47249f-baec-4f9f-afef-1566d29be6a5) button to open the ‘Clients to Copy’ dialogue. 

4. From the ‘Client’ tab window in the dialogue select the client or clients you wish to copy to the new project. 

![image](https://github.com/user-attachments/assets/f7747797-b95e-4761-9756-42838a445e89)

5. From the ‘Current client sessions’ tab window in the dialogue select the session or sessions you wish to copy to the new project. You can only access sessions from the currently loaded client.

![image](https://github.com/user-attachments/assets/0d06a376-07e2-4b62-adea-232807f46796)

6. From the ‘Current Session Recordings’ select individual recordings from the current client. You can click and drag or <ctrl> click to multiselect recordings and then check or uncheck the selected recordings.

![image](https://github.com/user-attachments/assets/f8900754-38da-40b5-870f-ccdc4218927d)

7. ![image](https://github.com/user-attachments/assets/f7ae9519-8055-4398-a258-c8084e1877c3) If you have separate prompts that deliberately differ because the target word has a upper case character in one prompt and lower case in the other then switch case sensitivity on.

8. ![image](https://github.com/user-attachments/assets/965ce49a-ac38-4c07-8c91-2c137816b68b) ‘By rep’ lists the recordings according to the order of the prompts. ‘By time’ lists them according to the time they were recorded.

9. After selecting the data to be copied, click OK to close the ‘Clients to Copy’ dialogue. The name(s) of the clients to be copied in full or in part will be entered in the clients to be copied  listbox in the ‘Create/Amend Project’ dialogue.

10. Finally, to add this data to the new or existing project click ![image](https://github.com/user-attachments/assets/024954c6-f54e-470f-96e8-90f45c1f081f) or ![image](https://github.com/user-attachments/assets/ba3e910a-5c65-47ae-9909-d2b2c43f82e2) as appropriate.

![image](https://github.com/user-attachments/assets/028fb955-da91-42b6-b15a-697243b23ee8)

***
### Backing up projects 
It is strongly recommended to back up your projects to an external drive, network drive or cloud repository.  You must back up ENTIRE project folders.  DO NOT BACKUP PART OF A PROJECT FOLDER.  
The Data.aa0 file in the project folder contains the database and small pieces of data less than 4 bytes.  Larger data chunks of data such as audio, ultrasound, video recordings are stored as Chunk???.aa0 files. 
