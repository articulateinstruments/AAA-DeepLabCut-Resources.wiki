***
### Recordings, Clients and Projects are three types of container that your data is stored in.

### Recording
* A **Recording** is a period of recorded data from one or more data sources. For example, it could be 10 seconds of audio, ultrasound and video that happened at the same time. Usually, one **Recording** is one sentence you get your **Client** to speak. 
* **Recordings** are contained inside **Clients**. A **Recording** always belongs to a **Client**.

### Client 
* A **Client** is the person you are recording, _ie._ your participant / patient.
* **Clients** are contained inside **Projects**. A **Client** always belongs to a **Project**.

### Project
* A **Project** is a self-contained database that can have many **Clients** and **Recordings** in it. This is a useful way to organize your work. 
* One **Project** is one database on your computer.
* A **Project** can be split up into smaller projects using AAA, but you _cannot_ split it up using _Windows File Explorer!_ 
* Some people like to have one **Project** for their whole research project; they like this because this makes data analysis comparing between **Clients** easier. Other people like to make one **Project** for each person they record, meaning that their research project consists of many **Projects** each with only one **Client**; they like this because it makes it easy to make backups if they have a very large amount of data _(which you should do often regardless of what organisation you prefer!)_. 

***
# How AAA stores your data
**AAA stores your data in a special database structure**. This is so it can work with different kinds of data fast and allow you to do complex analyses.

**A database is always stored inside one folder in _Windows_**. It consists of:

* A core database file (_Data.aa0_) which contains every bit of information smaller than 4 bytes. This includes annotations, prompts, client details, and other small pieces of information.
* Each single unit of information larger than 4 bytes is a separate file. This includes audio, video, ultrasonic and EPG data. These files are called "_Chunk_" files (for example _Chunk_1.aa0_, _Chunk_2.aa0_, etc.).

<details><summary><img src=
"https://github.com/user-attachments/assets/cbf71795-66f4-4426-a796-075fc6e6bf35"
></summary><sup>
Never copy, move or backup files inside project/database folders, only copy, move or backup the whole folder. If you change any files inside a folder you will corrupt all your data. We cannot rescue your data if you destroy it like this.
</sup></details>

<details><summary><img src=
"https://lh7-rt.googleusercontent.com/docsz/AD_4nXcPOAld1RpJHN87ESwaSHO0Qyqv1Q7ofkhc6LYsMn6HoKktelJPjR_JoE1-NYrgxHfMVY4rEHIuPRvYrX9RWrqeK8v8B_djQWTD_nfauz1nhTY2g9uyMzGeBwxrm1J6FmX03dvSZC5MMjPM6SBN5axgw1IqkFCF9SfBUOOlFYKz7PGflFrWx-s?key=vs8O9xC8Av12mEtyms5ZVA"
></summary><sup>
Recorded input. Old Data Files. Data.aa0. Chunk-1.aa0. Chunk-2.aa0. Chunk-3.aa0. Database = Project. Data Files. Analysis data (Tabbed text). Client. Session. Project.
</sup></details>

The software can cope with data that does not have a regular sample rate. Every frame or sample of data is time stamped to the nearest 100,000th of a second _(which is every 10 microseconds)_. The only exception to this is audio data; audio data is the ground truth for all other data streams. Audio data must have regular sample intervals and must have a sample rate associated with it. It gets the sample rate from the recording device, but you can change it manually if it's incorrect. Even if this rate is inaccurate, it becomes the clock to which all the other streams are synchronised. 

**Every recording must have an audio track**. i.e. other data streams cannot be recorded by AAA without audio. AAA can load any database made by AAA, but it can only load one database at a time.


