Some D4 tags include a Snapshot GPS sensor. This type of GPS gathers information from the GPS
satellites when the animal is at the surface but does not try to decode the position. This makes it
both very fast and low power. 

A normal GPS can take 5-200 s to get a position depending on how
long it is since the last one. This is way too long for many marine animals that only come to the
surface briefly. In comparison, the D4 GPS takes a snapshot in less than 0.1 s no matter how long
since the last one. But the D4 GPS stores a data packet of 64 kBytes for every snapshot whereas a
normal GPS could store a position in 16 Bytes. The snapshot GPS therefore uses 2-3 orders of
magnitude less power but 3-4 orders of magnitude more memory because all of the analysis steps
that reduce the size of the data are done after you recover the tag.

Processing the snapshot data after a deployment to resolve position involves three steps: first the
snapshot data packets must be searched to find which GPS satellites were present and to determine
the arrival times of their coded signals. This results in what are called 'pseudo-ranges' from each
satellite. By themselves, these do not tell you the position but they do give you a good indication of
whether a position will be decodeable. At least 4 satellites must be received with good signal-tonoise ratio to decode a position but 5 or more satellites will give a more reliable position. 

The second step requires estimating a starting position and clock offset for the tag. This may be easy if
you know where the animal was tagged and you configured the tag on a computer that had the
correct time and time-zone. But if the tag had a delayed start or your computer did not have the
correct time, then you may need to work harder. The third processing step involves calculating the
animal's position from the pseudoranges and the positions of the satellites (these are called the
ephemeri). In a normal GPS, the ephemeri are decoded from the messages sent by each satellite and
this is what makes a GPS take so long to acquire a position. The ephemeri are also published on the
web (with a day or more of delay) so the snapshot GPS software tools download them directly from 
the internet. As a consequence, if you are in the field with no internet connection, you will only be
able to do the first step in the processing.

_**Pseudo-ranges**_

The data captured by the snapshot GPS is stored in .bin files after unpacking the .dtg files using
d4read (see Section 1). There will be a .bin file associated with every .dtg file if a GPS capture
occured during the interval spanned by that .dtg file. This depends on the animal's behaviour, the
configuration settings of the tag, and the location of the tag on the animal. If the tag does not come
out of the water, no GPS grabs will be taken and no .bin file will be made.

Processing the .bin files to calculate pseudo-ranges is fully automatic but is time consuming. It can
take a day or more to process an entire deployment depending on the number of captures and the
speed of your computer. The instruction to do this is:

`d3preprocgps(recdir,depid);`

d3preprocgps analyses each .bin file in turn and generates a much smaller file (called the same as
the .bin file but with an ending 'gps.mat') containing the decoded pseudo-ranges. This tool also
reports and graphs information on the satellites found in the data and their signal-to-noise ratios.

You can just let the tool run but if you want to get an idea of whether there are good captures in the
data (i.e., with 4 or more satellites that may yield a position), have a look at the results on the screen
for each capture. The first column is the satellite number. There are 32 GPS satellites, called Space
Vehicles (SV) in NASA-speak, and these are numbered 1..32. The second column is the received
power of each satellite. The received power has to be greater than about 200 for that SV to be
usable. So you are looking for captures that have preferably at least 5 SVs with power > 200.
When d3preprocgps is finished, gather the results from all of the 'gps.mat' files into a structure
that will be used in the next steps:

`OBS = d3combineobs(recdir,depid);`

_**Work out starting estimates:**_

The GPS position decoding algorithm requires fairly good estimates of the start position of the tag
and its clock offset with respect to GPS time. The position needs to be accurate to within about +/-
0.5 degree in latitude and longitude, and the clock offset needs to be correct within about +/- 20s.
You may already have accurate enough starting estimates if you know the position where the animal
was tagged, the tag was configured to start soon after (so the animal couldn't have gone far), and
you configured the tag on a computer with the correct time and time-zone. In which case, you
define the starting position as:

`pos = [your_latitude, your_longitude];`

`tc = 0 ; % no clock offset`

Latitude and longitude are always in decimal degrees and are negative for
southern hemisphere latitudes and for longitudes west of Greenwich. So, for example, Chatham on
Cape Cod is at pos=[41.7,-69.9]. One decimal point of accuracy is fine for the starting position.
Most likely you know the rough start position (e.g., within 0.5 degree) but are not sure about the
clock offset. In which case, do this:

`[tc,rerr] = gps_timesearch(OBS,pos,[-30,30],200)`

In this line, pos is your starting position estimate and [-30,30] defines the clock offset time range to
search, i.e., -30 to +30 seconds with respect to the true time. The outputs are:

tc is an estimate of the time offset between the tag clock and GPS time, in seconds.

rerr is an estimate of the location error (in metres) that will result in the first GPS location if you
use this clock offset. 

If rerr is less than a few hundred metres, give tc a try. If rerr is
high, then either your starting position estimate is not good or you need to allow a larger/different
time offset search.

A +/- 30 second search should be plenty for typical clock offsets that come about from incorrect
setting of the time on the computer that you use to configure the tag. However, the computer must
be set to the local time AND to the correct time zone and needs to correctly account for any change
of hour due to summer/winter time. To check this is correctly configured, go into the computer's
date and time tool (usually at the bottom right of the window for Windows PCs) and select 'Change
date and time settings'. If the time zone is correct for your area, the summer/winter time changes
will also be handled properly. Remember that it is the last computer you use to talk to the tag before
a deployment that sets the time on the tag.

If you suspect that the computer was set to the wrong time-zone, you will need to do a wider search.
For example, if you think that the computer was set one hour ahead or behind the correct time, you
may need to check both around +3600 seconds and -3600, i.e.:

`[tc,rerr] = gps_timesearch(OBS,[lat,long],3600+[-30,30],200)`

`[tc,rerr] = gps_timesearch(OBS,[lat,long],-3600+[-30,30],200)`

If you are still not getting small enough rerr, one of the following steps might be needed.
If you really don't know within +/- 2 degrees what the start position is, do the following:

`check_sv_elevation(OBS,latr,longr,tcr);`

Here latr, longr and tcr are vectors defining the ranges of values to search over. Each vector
contains two values, e.g., the minimum latitude and the maximum latitude in the case of latr. For
example you could use: latr=[47,53], longr=[-64,-74],tcr=[-60,60]. The larger the area and time
span over which you search, the longer it will take. check_sv_elevation looks at which satellites
should have been visible over the first 30 mins to 1 hour of GPS captures and compares these to the
satellites that were actually detected. It will give you an idea of the most likely starting point with
+/-1 degree resolution. This can be improved further as follows.

If you know the starting point within +/- 3 degrees (e.g., as a result of running check_sv_elevations,
run the following:

`find_start_point(OBS,latr,longr,tcr) ;`

As before latr, longr and tcr are vectors defining the ranges of values to search over. This function
is slower and more precise than check_sv_elevation and so needs to be used with a smaller search
range. If you get a likely starting point for the GPS track from find_start_point, you can then try to
get the time offset using gps_timesearch as above.

_**Compute positions**_

Armed with an estimate of the start position (pos) and clock offset (tc), you can run the GPS
processor on the pseudo-ranges to compute the track. This can take several hours if there were a lot 
of captures. The function plots the decoded positions as it goes but these can include the occasional
outlier due, e.g., to insufficient satellites in a capture. These inaccurate positions are automatically
detected and removed from the final track.

`[POS,N,gps] = gps_posns(OBS,pos,tc);`

This function returns three things:
POS is a structure containing the latitude, longitude and time of each reliable decoded GPS
position. The latitude and longitude are in decimal degrees and the time is in the Matlab/Octave
datenum format (a single number that can be used to encode date and time).

N and GPS are matrices/structures that contain all of the decoded positions including the unreliable
ones, and some information on accuracy. You will likely not need these but you should save them
just in case (see step 4 below).

To plot the track do:

`plot(POS.lon,POS.lat,'g.-')`

To add a background map showing coastline, places and topography in the area, do:

`plot_google_map('MapType','hybrid')`

You may need to force the map to cover a larger area if the animal is far off-shore and you want to
see the nearest land-mass on the map. To do this, enter the longitude and latitude limits you want
the map to have using:

`axis([lon_min,lon_max,lat_min,lat_max])`

and then re-run `plot_google_maps` line to refresh the map.

_**Save results**_

First save all of the outputs of gps_posns in a .mat file in case you need to check them later:

`save([depid,'trk.mat'],'POS','N','gps')`

This will make a file in your current working directory called the same as your deployment id but
with a 'trk.mat' ending.

Then generate a .nc file for the GPS track data. For this you need the info structure that you made. If you need to read this in from a .nc file, use load_nc.

First we need to convert the absolute time stamps in POS into time in seconds since the start of the
tag deployment. This makes it easier to connect the GPS positions with the other data collected by
the tag:

`gpst = gps2tag_time(POS.T, info) ; % seconds since 'tag-on' for each gps position`

Now generate a data structure with metadata the same way as for pressure and acceleration:

`POS = sens_struct([POS.lat,POS.lon], gpst, depid, 'pos');`

Note that instead of a sensor sampling rate, we passed the time of each track point to sens_struct
because the track is irregularly sampled.

You could use add_nc to save POS in the .nc file for this deployment or you could make a new .nc
file containing just the track using:

`save_nc([depid,'trk'], info, POS)`

This will make a file called the same as the deployment id but with a 'trk.nc' ending in your current
working directory