**CALIBRATING D4 DATA**

**#Before you start**

If you are working with a new dataset, pick an appropriate deployment id for your dataset. 

Typically
you should follow the standard DTAG protocol: 
2-letter Latin or common species initials, 2-digit year, underscore, 3-digit Julian day of year, 1-letter animal of the day, e.g.:
                                                 
                                                              depid = 'mn17_283b'

To find out the Julian day for example for 5th July 2018, use:
`julian_day([2018,7,5])` 

It is a good idea to keep to this naming convention because it will avoid that you end up naming
your data the same thing as someone else has. It will also make it easier to search for data in
archives. Unfortunately, we have not been very strict in the past about whether the species initials
are taken from the Latin binomial (which is preferred) or the common name. So you will find
DTAG data from sperm whales that is labelled 'pm' and 'sw'. Unless there is a compelling reason not
to, please use the Latin binomial.

