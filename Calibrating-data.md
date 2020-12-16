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

The quality of the calibration information in the tag depends on you. Before using a tag in the field,
you should do the usual flips to check the accelerometers and magnetometers. You should also
lower the tag into water for a few metres using a measured string to check the pressure sensor.
These tests should all be done with the configuration settings (e.g., depth and accelerometer ranges)
that you are planning to use in the field. Check the data from these tests using the steps here to
make sure that you get reasonable answers.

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
each channel of X.x to convert the data into familiar units. But first
you need to organise the metadata for the deployment. For this, check the Prep Metadata Page on this Wiki. 

_**Making sensor structures**_

As well as the general metadata for a deployment, some sensor-specific metadata is needed with
each type of sensor data as well, for example defining its units, axes and sampling rate. Sensor data
and metadata are combined together in a sensor structure that, like info, has a basic set of fields but
to which you can add more fields. sens_struct is a tool for making a sensor structure that is
appropriate for each data type. For many D4 devices, the temperature data is in channel 7 of the
sensor cell array that is returned by d3readswv or d3readswv_commonfs. So to make a temperature
sensor structure from the data in this sensor channel, you do:

`T = sens_struct(X.x{7},X.fs(7),depid,'temp');`

For depth data, assuming that the pressure sensor is in channel 8 of X.x, you do:

`P = sens_struct(X.x{8},X.fs(8),depid,'press');`

For acceleration data and magnetometer data which are usually in channels 1-3 and 4-6,
respectively, you do:

`A = sens_struct([X.x{1:3}],X.fs(1),depid,'acc');`

`M = sens_struct([X.x{4:6}],X.fs(4),depid,'mag');`

Note that the order of the sensor channels may change if your tag was recording a different set of
sensors (e.g., ECG, light). Use d3channames to check.

To find out what sensor types are supported by sens_struct, just type sens_struct and then the return
key in the command window. To tell sens_struct that your data corresponds to a particular sensor
type, you give the first few letters of that sensor type in the last argument to sens_struct, e.g., 'acc'
for acceleration.

You can find out what is in any of these structures by typing its name and the return key in the
command window. Do this for P and you will see that it claims that the units are in mH2O (i.e.,
metres of depth) which is a complete lie! The sensor structure fields are expecting that you will now
calibrate the data, i.e., convert it from the raw tag units to the units that are listed in the structures.
The advantage of making the sensor structures before applying the calibrations is that now the
calibration constants will get added to the sensor structures so that all the processing steps you
apply to each sensor will be recorded.

_**Getting, applying and improving calibration information**_

For D4 tags, the calibration information is stored on the tag itself in a set of information called the
'attributes' of the tag. The attributes include the capabilities of the tag (e.g., whether it includes a
GPS) and the calibration information for each sensor and each setting, e.g., for the accelerometer in
each of the full-scale modes: 8g, 4g, and 2g. When you offload data from the tag, the attributes are
automatically added to each of the xml files for the deployment. If the attributes have been setup
correctly in the tag, they should be a good starting point for calibrating the tag data.
Get the calibration constants for this tag deployment:

`CAL = d4findcal(recdir,depid);`

This will read the attributes of the tag and automatically pick the calibration constants associated
with the configuration settings that were used for the deployment. The CAL structure contains a 
field for each of the main sensors in the tag (ECG, light and sonar are not yet included and we have
different steps for these sensors).

The CAL information has to be applied to each sensor channel separately and this is followed by
some checks and adjustments that are specific to each sensor type. Follow the order below:

**1.** Temperature

The temperature measurement is internal to the tag and is not very accurate so it cannot be used as
an ambient temperature measurement without careful calibration (and even then it will lag behind
the true ambient temperature by many seconds). It is however useful for compensating temperature
effects in the other sensors. This is why it has to be checked first. The temperature sensor
calibration may be several degrees off from the true temperature although the scale factor will be
about right. For most things this doesn't matter but if you want more precise temperature you can
measure the temperature offset of the sensor in the tag (e.g., by letting the tag record at a known
temperature) and add it to the calibration using:

`CAL.TEMP.poly(2) = CAL.TEMP.poly(2) + temp_offset; % add your own temperature offset`

Either way, you apply the calibration to the temperature sensor by doing:

`Tc = do_cal(T,CAL.TEMP);`

The data in Tc will now be roughly in the correct units (degrees C).

**2.** Pressure

Pressure sensors tend to drift with temperature so the pressure calibration needs the temperature
data in order to correct this drift.

`Pc = do_cal(P,CAL.PRESS,'T',Tc) ; % apply cal to the pressure using the calibrated temperature`

Plot the resulting pressure data to check it:

`plott(Pc)`

For aquatic animals, the pressure should be close to 0 when the animal surfaces (surfacings are
usually obvious in the pressure plot as times when the pressure reaches the fairly flat line that joins
the highest points). The zero-pressure offset of the sensor is often a little off due to both errors in the
pressure sensor and temperature sensitivity. There are two tools that you can try to fix the pressure
data. fix_pressure tries to correct temperature sensitivity and offset assuming that these are constant
throughout the deployment. It is called like this:

`[Pf,pc] = fix_pressure(Pc,Tc); % Pf is the hopefully 'fixed' pressure sensor structure`

The tool will tell you if it couldn't make a temperature correction, in which case try the next option
below. If the tool seemed to work, do plott(Pf) to check that the top of the dive profile is flatter and
closer to 0. If you are content with the result, you need to add the corrections that fix_pressure made
to the calibration structure in case you want to do the calibration again (e.g., at a different sampling
rate):

`CAL.PRESS.poly(2)=pc.poly(2); % update the CAL for the pressure sensor offset`

`CAL.PRESS.tcomp=pc.tcomp; % and the temperature compensation`

If Pf still doesn't look correct when the animal surfaces and the '0' pressure seems to be changing
over time, try the other tool:

`Pf = fix_offset_pressure(Pc,300,400);`

The two numbers 300, and 400 control how fix_offset_pressure searches for potential surfacing
intervals and these need to be adjusted to match the behaviour of your animal. The first number is
the search interval in seconds that is used to find surfacings. This should be chosen to be a little
more than the usual dive duration. The second number controls how quickly the zero-depth offset is
allowed to change. This should normally be several times larger than the first number (i.e.,
preventing the offset from changing quickly) unless the plot of Pc suggests that the depth sensor is
making steps in its zero offset (this could happen if the sensor gets hit or gets some sand wedged on
to the diaphragm). Plot Pf and adjust the two numbers in fix_offset_pressure up or down as required
to make the surfacings look reasonable.

_**Saving the results**_

Having already invested some effort into calibrating the sensor data, it is a good idea to start saving
the results in case Matlab/Octave crashes. There are two things to save: the CAL structure and the
calibrated sensor structures.

Save the CAL structure to a calibration file for this deployment as follows:

`save([depid,'cal.mat'],'CAL')`

This will make a file called the same as your deployment id but with a 'cal.mat' ending in your
current working directory. You can retrieve this file later using: 

`CAL=d4findcal(depid);`

To save the sensor data, first make a name for the .nc file that you are going to create. This should
start with the deployment id and then indicate what is in the file and the sampling rate. There are no
rules for this but some ideas are here:

**trk** = position data from GPS

**sens5** = sensor data at 5 Hz rate

**p** = depth data only

**pAM25** = pressure, acceleration, magnetometer at 25 Hz

**aud** = clips of audio

Following the name with the sampling rate in Hz is a good idea and it allows you to have multiple
versions of the data with different sampling rates. If you decide to have an ending 'sens5', you can
make the full .nc file name like this:

`ncname = [depid,'sens5']`

Use this to make a .nc file with the info structure that you made in Section 3, and the sensor data
that you have calibrated so far. You can add more data to this file later using add_nc. It is important
to put info into every .nc file you make for this deployment because it ensures that each file is selfcontained with all of the deployment metadata.

`save_nc(ncname,info,Tc,Pf);`

Note: Use Pc in the line above if the initial calibration was fine and you didn't need to run the
correction tools. 

_**Acceleration**_

The accelerometers in D4 tags tend to vary a little in sensitivity and offset but don't seem to be very
temperature sensitive. Fortunately, the constant gravitional field strength makes it straightforward to
infer the sensitivity and offset of each sensor axis of an accelerometer. auto_cal_acc takes the
existing calibration and automatically tries to improve it based on the data. This function first gives
you the option of selecting a sub-section of the full data: If the deployment includes a lot of time
when the animal is at the surface or hauled out, or when the tag is off the animal, this doesn't
provide useful information for the automatic calibration procedure. Use the mouse and the 's' and 'e'
keys on the plot to select a data section that represents relatively active behaviour (this should
encompass a lot of the deployment - if you just select one dive, the calibration may only be good for
that dive). When you have selected the data on which to focus, press the 'q' key and auto_cal_acc
will try to improve the calibration reporting the resulting improvement in terms of how far the
accelerometer data is from the gravitational field. A small percentage is better and **values around 2%**
or lower are very acceptable.

`[AA,ac] = auto_cal_acc(A,CAL.ACC);`

Use `plot(check_AM(AA))` to make sure that the calibration looks good. Well-calibrated
accelerometer data should give a f**luffy but flat line in this plot**. The fluffiness comes from specific
acceleration, i.e., moments when the animal is accelerating or decelerating. If you zoom into times
when there isn't much specific acceleration, the plot should be pretty close to a flat line at 9.8 m/s2.

If this looks good, save the improved calibration:

`CAL.ACC = ac;`

The calibrated acceleration, AA, is not yet correct because it doesn't account for how the sensor is
oriented in the tag. auto_cal_acc works in the sensor frame (i.e., with respect to how the
manufacturer of the sensors defines its x, y and z axes), not the tag frame, because it is trying to
figure out how to correct each axis of the sensor. To apply the calibration and convert the sensor
axes to the tag axes do this:

`Ac = do_cal(A,CAL.ACC) ; % Ac is now in the tag frame`

Finally, add Ac to the .nc file and update the calibration file with the new calibrations:

`add_nc(ncname,Ac);`

`save([depid,'cal.mat'],'CAL')`

_**Magnetometer**_

The magnetometers used in D4 tags are sensitive to temperature and can drift over time. Magnetic
field measurements can also be affected by metallic parts in the tag either warping the flux lines (a
so-called 'soft iron' effect) or having a small magnetic field of their own (called a 'hard-iron' effect)
due, for example, to being near a permanent magnet at some time. This combination of factors
makes magnetometers more prone to error than accelerometers and makes data-driven calibration
essential: The calibration constants you get when you calibrate an accelerometer by doing the flips
might be good for several deployments, but they will likely only serve as a starting point for
calibrating the magnetometer.

Fortunately, as with the accelerometer, the locally-constant magnetic field strength makes it
straightforward to infer the sensitivity, offset and temperature sensitivity of each sensor axis of a
magnetometer. This is no longer so simple if the magnetic field strength changes over the course of
the deployment because the animal travels a long distance (see below for more on how to deal with
magnetometer data in long deployments). For short (e.g., < 2 day) deployments, you need to first 
determine the magnetic field strength for the area in which the animal was tagged. The [NCEI Geomagnetic Calculators](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml?useFullSite=true) are a good resource for this. The field strength needs to be in
micro-Teslas (µT) and should be a value between 20 and 80. You don't need a very accurate value
for magnetometer calibration so the magnetic field map included in the docs directory of the
d3matlab tools may be good enough.

auto_cal_mag takes the existing calibration and automatically tries to improve it based on the
magnetometer data, the local field strength, and the tag temperature (the Tc that you calibrated
earlier). As with auto_cal_acc, you have the option of selecting a sub-section of the full data to
exclude time when the animal is at the surface or hauled out, or when the tag is off the animal. Use
the mouse and the 's' and 'e' keys on the plot to select an extensive data section that represents
relatively active behaviour. When you have selected, press the 'q' key. auto_cal_mag will then try to
improve the calibration and will report the resulting improvement in terms of how far the
magnetometer data deviates from the local field strength. **A small percentage is better and values**
**around 2% or lower are good.**

`[MM,mc] = auto_cal_mag(M,CAL.MAG,field,Tc);`

Use `plot(check_AM(MM))` to make sure that the calibration looks good. Well-calibrated
magnetometer data should give a **flat line in this plot with a little fluffiness**. The fluffiness comes
from rapid changes in orientation. If you zoom in, the plot should be a fairly flat line at the field
strength in µT with occasional small deviations. If this looks good, save the improved calibration:

`CAL.MAG = mc;`

As with acceleration, the calibrated magnetometer data, MM, is not yet correct because it doesn't
account for how the sensor is oriented in the tag: auto_cal_mag works in the sensor frame not the
tag frame. To apply the calibration and convert the sensor axes to the tag axes do this:

`Mc = do_cal(M,CAL.MAG) ; % Ac is now in the tag frame`

Finally, add Mc to the .nc file and save the updated calibration file:

`add_nc(ncname,Mc);`

`save([depid,'cal.mat'],'CAL')`
