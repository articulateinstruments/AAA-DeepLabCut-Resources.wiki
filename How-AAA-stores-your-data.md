To cope with many different data streams recorded at different sample rates and allow complex annotation queries, a Articulate Assistant Advanced uses a database structure. 

AAA can load any number of databases, one at a time. Each database is located in a separate folder and consists of a core database file (Data.aa0) containing records smaller than 4 bytes such as annotations, prompts, client details etc. Records larger than 4 bytes such as audio, video, ultrasonic and EPG recordings are held in separate files (Chunk_1.aa0, Chunk_2.aa0, etc). Every frame or sample of data is time stamped to the nearest 100,000th of a second (10microseconds). The software can therefore cope with data that does not have a regular sample rate.  The only exception to this is audio data; audio data is the ground truth for all other data streams. Audio data must have regular sample intervals and has a nominal sample rate associated with it which is received from the recording device. Even if this rate is inaccurate, it becomes the clock to which all the other streams are synchronised. **A recording must have an audio track.** i.e. other data streams cannot be recorded by AAA without audio.

The AAA software allows you to:
* Create as many databases as you wish
* Transfer data between databases
* Import data in standard file formats  _(*.wav, *.epg, PRAAT textgrid, *.avi,,EMA pos.* etc)_
* Export data to those standard file formats
* Calculate values from data and export those values and/or plot them.
* Create publishable quality graphics from the data.

Each database is called a _project_. All data within a _project _can be compared and analysed as a group.  Each recorded data channel can be filtered, smoothed, differentiated, combined with other data channels, etc. Key features like peaks, valleys, midpoints etc can be found automatically and labelled. 

Data values, durations of labelled regions and many other pieces of information can be exported to Excel  or R for charting or statistical analysis. Sophisticated queries can be carried out on labelled data to extract only the information that is required.

Movies of articulatory data can be created for use in presentations and played in slow motion if required. High quality charts suitable for 600dpi journal and book publication can be generated from the various displays.

AAA provides a powerful tool for multichannel speech analysis but we are always on the lookout to improve the utility of the software. So if you have ideas for new features please get in touch and we’ll see what we can do.

![UML diagram depicting how data is conceptually stored within the AAA database.](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcPOAld1RpJHN87ESwaSHO0Qyqv1Q7ofkhc6LYsMn6HoKktelJPjR_JoE1-NYrgxHfMVY4rEHIuPRvYrX9RWrqeK8v8B_djQWTD_nfauz1nhTY2g9uyMzGeBwxrm1J6FmX03dvSZC5MMjPM6SBN5axgw1IqkFCF9SfBUOOlFYKz7PGflFrWx-s?key=vs8O9xC8Av12mEtyms5ZVA)

> **WARNING**: Don't copy or move subsets of files in project folders. When using AAA, data gets deleted and rewritten. The associated chunk files get deleted and can be reassigned to a different data type as new annotations or analysis values are created. It is very risky to save time when moving projects between machines to copy only parts of a database based on date as some chunks whose date shows as old may nevertheless have been modified. Windows has a bad habit of showing the creation date and not the modification date. The result can be a corrupted database.

