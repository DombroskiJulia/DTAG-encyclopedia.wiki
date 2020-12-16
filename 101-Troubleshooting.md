Here are some items to check/try to fix common issues 

**1.** Some of the tools that read in the raw data files (e.g., d3readswv, d3audit) generate helper files to
make subsequent calls faster. These files are stored in your current Matlab/Octave directory and
start with an underscore character, e.g., '_mn18_175ddir.txt'. You don't normally need to do
anything with these files - they are just for internal use of the tools. However, if you change the raw
data either by adding or removing files, these helper files will no longer be current. This might
happen because you get more data for the same deployment or because you find that some of the
data files were recorded when the tag was not on the animal. To force the software tools to re-read
the raw data and re-generate the helper files, you do this:

`clear_cues(depid)`

**2.** If d3readswv or any of the tools that require a recdir are not working, check that you have the
right directory and that the hard drive is plugged in if you are using an external drive. Windows
arbitrarily changes the drive letter it assigns to drives (e.g., from 'e:' to 'f:') so check in the Explorer
window or in 'My Computer' to find out what letter it is calling your drive.

**3.** Make sure you have the latest Matlab/Octave tools and that you have added their paths (including
sub-folders) to the Matlab/Octave search path.