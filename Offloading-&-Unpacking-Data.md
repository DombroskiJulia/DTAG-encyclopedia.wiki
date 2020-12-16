Got the tag back? Lucky you! This is when the work actually starts! Here are the next steps. 

# Unpacking DTGs

Data from all versions of the DTAG are stored in .dtg files. This is a compact file format that was
developed specifically for DTAG data and contains all of the data collected by the tag along with
information about the configuration of the tag, as well as calibration data, and timing information.
The .dtg format is a complete stand-alone archive of the tag data that is suitable for long-term
storage but it depends upon having the reading software. For D4 data, the reading software is called
d4read.exe. Make sure that you store a copy of this programme with D4 data for long-term storage.

To unpack data, just double click on d4read.exe and enter the requested information. 
To change the data directory, type y and then enter the full directory path. 

Unfortunately you cannot copy and paste into this window so it will help if your directory names are fairly compact! Then enter the first
few letters of the name of the files in the data directory. Usually the directory will only have data
from one deployment and in which case, just enter the first letter of the files. 

You will get a list of files to choose from. Type a to convert all of them or enter the numbers on the left hand side of the
directory list of the files you want to convert. 

The programme will work through all of the files you specified, unpacking each one. It will report any errors that it encounters and give a summary of the number of undecodeable 'chunks' at the end. It is normal to have a few (even up to 50-100) bad
chunks in each file expecially if it is a large. These come about from errors in the flash memory
used in the tags and normally just lead to a brief glitch or outage in the sound data. As each 'chunk'
of data spans only about 2000 audio samples, these glitches are very short. If you get a large
number of errors in a particular file, it may be advisable to try offloading it again from the tag to see
if that reduces the error count.

After unpacking, each .dtg file will have generated a number of output files. These vary according
to the tag type and configuration. The most common file types are:

**.bin** Snap-shot GPS data in a D4 binary file format.

**.swv** Movement and other sensor data in a WAV format file.

**.wav** Audio data in a WAV format file.

**.snr** Sonar data in a WAV format file.

**.ecg** ECG data in a WAV format file.

**.tlog** Text (CSV) file containing timing data for two clock sources in the D4. Not used so far.

**.vlog** Text (CSV) file containing the battery voltage as a function of time.

**.wavt** Text (CSV) file containing timing information for all WAV format data sources.

**.xml** XML file containing metadata defining the recording conditions and sensor parameters.

The number of these files is one reason why the .dtg file is a good choice for archiving - it is much
safer to store one file than 9. The .dtg file is also a lot smaller because of compression that is used
with the audio (and some other WAV format) data. The WAV format files are uncompressed
whereas the .dtg files use loss-less compression (similar to using zip compression on files).

Even if a tag records continuously, the size of each individual file collected by the tag is limited to
700MB or 231 audio samples, whichever is smaller, to facilitate post-processing and archiving as
well as to conform with some WAV file readers. As a result, a single deployment may generate a
number of files. If the recording is not interrupted by a stop condition (see d4_configuration.exe for
an explanation of these), these files will be contiguous, i.e., there should be no data outage between
adjacent files. If the tag stopped during a deployment (e.g., because you programmed a duty cycle,
or you set a dry threshold or a stillness threshold), the files will not be contiguous. In either case, the
data can be handled just fine by d4read and the Matlab/Octave tool.

If you need to change the names of all the files in a recording without altering the suffixes or the
three digit file numbers, use change_fnames. For example, if the data directory is
'e:/mn18/mn18_175d' and the files are currently called mn175d001 etc., and you want to change
these to mn18_175d001 etc., you would do the following in Matlab/Octave:

`change_fnames('e:/mn18/mn18_175d','mn175d','mn18_175d')`

Very rarely, a chunk error can occur in a data chunk that contains configuration information. If that
happens, d4read will not know how to decode subsequent data from the sensors that were defined in
that chunk and will display messages like 'data for uninitialised chunk'. This can be overcome by
running a repair on the .dtg file but the tools for doing this are not yet easy to use. So if you find a
problem like this email me and we can try to solve it.

A note on time: The D4 tags keep time using UTC (i.e., GMT) so all references to time in the files
produced by the tags (e.g., the .xml files) are in UTC. The time clock in the tag is configured by the
host computer everytime you talk to the tag so it is important that the computer is setup to the
correct time otherwise the tag will get it wrong. The important thing to remember is that the
computer should be set to LOCAL time and should have the correct time zone setting. That way, the
tag can figure out what the UTC time is. 