**#Before you start**

The DTAG is a research tool which is in continuous development and is constantly being adapted to
work with different species, measurements and conditions. In contrast, a commercial tag necessarily
represents a frozen technology in order to be produced in quantity at a price that generates profits.
In effect, with DTAGs you are accessing the technology at an earlier stage of development than you
do when you access a commercial tag. This is reflected in the less-polished interface and the
extensive data processing and checking steps required with DTAGs. However, commercial tags
have their own problems when it comes to reading and checking the data: The file sizes and formats
can be clumsy and you may need to work out for yourself how to get the data into a processing
programme such as Matlab/Octave. Moreover, many of the data checking, calibration improvement,
and metadata preparation steps in this document are just as applicable to commercial tags as they
are to DTAGs. So, yes, DTAG's are a bit tricky to use and you need to be a participant in the
technology, not just a user. But the benefits are that you get to use something new and different, and
that you trust the results because you have invested time in learning how to check them.

# **CALIBRATING D4 DATA**
## Name conventions

If you are working with a new dataset, pick an appropriate deployment id for your dataset. 

Typically
you should follow the standard DTAG protocol: 
2-letter Latin or common species initials, 2-digit year, underscore, 3-digit Julian day of year, 1-letter animal of the day, e.g.:
                                                 
`depid = mn17_283b`

To find out the Julian day for example for 5th July 2018, use:

`julian_day([2018,7,5])` 

It is a good idea to keep to this naming convention because it will avoid that you end up naming
your data the same thing as someone else has. It will also make it easier to search for data in
archives. Unfortunately, we have not been very strict in the past about whether the species initials
are taken from the Latin binomial (which is preferred) or the common name. So you will find
DTAG data from sperm whales that is labelled 'pm' and 'sw'. Unless there is a compelling reason not
to, please use the Latin binomial.

You need both animaltags.zip and d3matlab.zip. The DTAG-4 uses the same tools as the DTAG-3
except in a few cases. All of the tools for both versions of the tag are in d3matlab.zip. These tools
should work equally well in Octave (if you discover any that do not, please email me with details).
Unzip these files and add the resulting directories (with subfolders) to the Matlab/Octave path. You
can do this with a pull-down menu option (the location of which varies annoyingly by Matlab
version), or you can type pathtool (followed by the return key) in the command window to access
the same dialog box. Remember to save the path (with the button at the bottom of the dialog box)
once you have added the tag tools directories.

## Off-animal data

Tags can detach from animals during deployment but continue recording. This is usually obvious in
the dive profile - it becomes flat apart from random brief movements due to waves passing. If the
duration of the off-animal data is short, it won't do any harm. However, if there is a lot of it, it will
take up unnecessary space in the processed sensor data files and it may also cause problems for the
automatic calibration algorithms. You can remove off-animal time in each sensor using the
animaltags tools crop and crop_to. 

But you can also simply remove excess .dtg files from the
deployment **before you read in the data**. **You shouldn't delete** these unless you are sure they contain
nothing of interest - even ambient sound levels recorded by a tag floating at the surface could be
useful. Better is to put them into a sub-directory called off_animal in the deployment directory. Put
both the .dtg files and all of the associated unpacked files in this sub-directory. To figure out if a
particular .dtg file was recorded off the animal, do the following:

`X = d3readswv(recdir,prefix,10,'pres',N) % replace N by the number of file you want to test`

`plott(X.x{2}) % the pressure is in the second cell`

If no dives are evident in this and subsequent .dtg files, they are most likely off animal and should
be moved to the off_animal sub-directory. When you have done this, run:

`clear_cues(depid)`

This forces the software to re-assess how many .dtg files there are the next time you run d3readswv
or any of the other reader functions.


# Reading DTAG-4 sensor data

Before you start, decide on a deployment id and put this in
a variable called depid. You also need to specify the directory where the raw data is, e.g.:

`recdir = 'E:\hs17\hs17_283b';`

This needs to be the full path including drive letter. In Windows, if you have a window open
showing the data files, you should be able to copy the directory path from the navigation panel at
the top of the window.

The raw sensor data from a DTAG deployment resides in a number of .swv files. To get the entire
sensor dataset, each file needs to be read in and checked. There are tools for doing this
automatically but, unless your deployment was very short, the size of the resulting sensor dataset 
can be so big that it will either not fit in memory or will at least slow down your computer
drastically. To get around this, the swv reading tool allows you to decimate (i.e., reduce the
sampling rate) of the sensor data and/or select a subset of the sensor channels to read.

To choose these options you first need to find out what sensors were recorded in a deployment and
what the original sampling rates were. To print a list of sensors and sampling rates:

`d3readswv(recdir,depid);`

In most cases, there will be more than one sampling rate across the sensors, for example, the
accelerometers will have been sampled at a higher rate than the pressure sensor or the
magnetometers. There is a good reason for this: acceleration signals contain high-frequency
information which may be useful for inferring behaviour whereas pressure and magnetometers tend
not to, at least to the same extent. This adds an extra complexity in choosing a decimation factor -
do you want to apply the same decimation factor to all sensor channels or use different factors on
different channels? Both are possible.

Here are some examples for how to read in the sensor data that may be useful. Of course, none of
these actions change the data in the original .swv files, so you can read the same data in multiple
ways. If you just want to get started with DTAG data without learning all of the different methods
for reading it in, just do the first step below and then go to the paragraph following option 7.

1. Read in all the sensor channels and decimate them to a common 5 Hz sampling rate. This is
useful to get an overview of a deployment, i.e., a dive profile and a general idea of the orientation of
the animal and its direction of movement. The full 5 Hz dataset should fit in memory even for a
very long (2 month) deployment.

`X = d3readswv_commonfs(recdir,depid,5);`

2. For smaller animals, a 5 Hz sampling rate may be too slow to capture rapidly changing
behaviours. Decimating to a common 25 Hz sampling rate may be better in this case but the
resulting dataset may only fit in memory for shorter deployments (up to 1-2 weeks).

`X = d3readswv_commonfs(recdir,depid,25);`

3. If you want to retain some high-frequency information in the accelerometer signals but reduce the
total size of the dataset so that it fits in memory, you can choose a decimation factor to apply to all
channels. For example, to read all the sensor channels and decimate each one by a factor of 10, do
this:

`X = d3readswv(recdir,depid,10);`

If the original accelerometer and pressure sampling rates were 200 Hz and 50 Hz, they will now be
decimated to sampling rates of 20 Hz and 5 Hz, respectively.

4. You can select a subset of channels to read in and decimate these. For example, to just read the
pressure sensor channel(s) and decimate these by a factor of 10, do this:

`X = d3readswv(recdir,depid,10,'pres');`

This is useful for quickly reading in the dive or altitude profile, e.g., to find out when the tag was
actually attached to an animal.

5. You might also want to read in just the accelerometer channels and process these in a different
way (and at a different sampling rate) than the other sensors. For example, to read the accelerometer
data without decimation do this:

`X = d3readswv(recdir,depid,[],'acc');`

6. If you really want to read in the entire sensor data at full sampling rate (this will only be feasible
for short deployments), do the following:

`X = d3readswv(recdir,depid);`

7. If you want to read in a section of the sensor data at full sampling rate from times t1 to t2 (in
seconds with respect to the start time of the deployment), do the following:

`X = d3getswv([t1,t2],recdir,depid);`

All of these methods for reading in sensor data will result in a structure, X, that contains three
fields: X.x, X.fs, and X.cn.

X.x is the sensor data. Because each sensor can have a different sampling rate, the length of the data
for each sensor over the deployment can be different. Accordingly, the sensor data is stored in a cell
array with one sensor channel per cell to allow for different sized vectors. You access members of a
cell array in Matlab/Octave using the curly parenthesis {} rather than the usual round brackets ().
For example, to access the 8th sensor channel and make it into a variable p, you do:

`p = X.x{8};`

To access the first three sensor channels (assuming they are all the same size and so can be put
together into a matrix, A), you do:

`A = [X.x{1:3}];`

If you used the 'info' option with d3readswv, X.x will be empty because this kind of read is just
getting the sensor information not the data.

X.fs is sampling rate of each sensor channel in Hz (i.e., samples per second). X.fs is a vector with a
number each sensor channel. To access the 8th element of X.fs, you would do X.fs(8).

X.cn is the identification number of each sensor channel. These are the id numbers that DTAGs use
to figure out what kind of data is in each sensor channel. X.cn is a vector with an id number for each
sensor channel and is usually used by other programmes rather than directly by yourself. For
example, use d3channames(X) to find out which channels are present in X and in what order. From
this you may find out that the pressure sensor data is, for example, in channel 8. In this case you
have all the information you need to plot the raw dive profile:

`plott(X.x{8},X.fs(8))`

If you do this, you may find that the plot doesn't make sense compared to what you expect the
animal to be doing. Depending on the tag, the depth numbers may be way too small. This is because
most of the data that comes off the tag is not calibrated. Calibration values need to be applied to 
each channel of X.x to convert the data into familiar units and this is the topic of Section 4. But first
you need to organise the metadata for the deployment. For this, check the Prep Metadata Page on this Wiki. 

