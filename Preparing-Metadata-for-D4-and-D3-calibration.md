It is really important to document data. This will be useful for you to help keep track of where data
came from and how it was processed. It will also save you a lot of time when you share data with
other people, or add data to public archives. There are growing efforts to define standards for the
metadata that should go along with tag data. The format adopted by the animaltags project has two
components:

(i) The use of the NetCDF file format for data. This is an international standard file format for
scientific data which makes it easy to add both general metadata (i.e., that applies to all the data
from a deployment) and data-specific information (i.e., that describes a particular kind or section of
data).

(ii) The definition of standard metadata structures for general and data-specific information. These
structures are extensible - you can add whatever additional information you want to them - but the
basic structures provide a guide as to what should be the minimum content.
There are some immediate advantages to using this format:

- The Matlab/Octave/R animaltags tools, and increasingly the DTAG tools, directly support this
format and make it easy to collect metadata as you perform calibration and processing steps on the
data.
- NetCDF files can be exchanged without problems between Matlab, Octave, and R on Windows
and Mac.
- Mail servers seem to be happy to deliver NetCDF files but will refuse Matlab .mat files.
- Journals that require datasets accompanying papers should accept this format.
Once you get used to using the NetCDF format, it will save you a lot of time and make your data
products more professional. But it might seem a bit more time consuming to begin with. To make it
more streamlined, take some time to define the researchers in your group and the species that your
group works with. This information is collected in two text files: researchers.csv and species.csv.

You will find templates for these in the user directory in the animaltag tools. These are files that you
need to edit and maintain yourself. You should move them to another directory on your
Matlab/Octave path so that they don't get overwritten when you download a new copy of the
animaltag tools. You can edit these files in any text editor and it is obvious from the first line in each
file as to what data needs to be entered. These files are simply used as a quick way for the
Matlab/Octave tools to preset some of the fields in the metadata structure that will be made for each
deployment. The first column of each file contains the shortcuts that the tools will use to access
specific lines from the files, for example, your initials in the first column of researchers.csv will be
used to find your affiliation, contact information and data use preferences.

_**General metadata**_

The general metadata for a deployment is called the info structure. The following line makes an info
structure for a deployment of a D4 tag by a person with initials 'xx'. Replace 'xx' with your initials
or the initials of whoever is the 'data owner'. Information on that person must be listed in
researchers.csv. The first two letters of depid are used to lookup the species in species.csv. If more
than one species matches these two letters, you will be asked to choose which one you mean.

`info = make_info(depid,'D4',depid(1:2),'xx')`

The fields in info will be preset to some relevant metadata. You can edit these fields to give extra information, e.g.,

`info.dephist_deploy_method = 'glue'; % or 'suction cups' if on a whale`

`info.dephist_deploy_locality = 'Husum, Germany';`

`info.project_name = 'UWE';`


It may be easiest to make a script for each field trip that will generate an info structure and add all
the extra fields that will remain the same throughout the trip, e.g.:

`info = make_info(depid,'D4',depid(1:2),'sp');`

`info.project_name = 'ONR Tag Design';`

`info.project_datetime_start = '2018/06/04';`

`info.project_datetime_end = '2018/06/10';`

`info.dephist_deploy_locality = 'Cape Cod, Massachusetts';`

`info.dephist_deploy_method = 'suction cup';`

`info.dephist_deploy_location_lat = 41.7; % the approx latitude of the tag deployment`

`info.dephist_deploy_location_lon = -69.9; % the approx longitude of the tag deployment`

To make a script, think of a suitable name, e.g., capecod18_info.m and then do:

`edit capecod18_info.m`

Select 'yes' if a window asks you if you want to create a new file. Copy in the above lines to the edit
window that opens up. Edit the lines to reflect your information, then save the file. Now can then
generate a personalised info structure by just typing capecod18_info at the Matlab/Octave command
line.

