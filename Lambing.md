BUG Rear type being calculated by number lambs born causing problems when the twin is a stillborn. 

BUG EID not properly being flagged as official ID if it starts with a US Country Code

BUG Can't look up a sheep if there is no breeding record that is potentially active so can't handle oops lambs or looking up the ewe record before she is due.

Fixed 23 Feb 2015 BUG _Can't look up sheep by name in this module._ 

BUG Next/Prev not yet implemented either. 

BUG Not getting all sheep with duplicate tags related to above?

BUG Should clear screen when update database is pressed

BUG Adding lambs the next day puts wrong date into the birth record

FEATURE Change the name of a stillborn lamb to be <year>-stillborn and a sequence number of some sort. Needed for accurate population data later.

BUG? What about adding lambs to a ewe that was not bred or after she has already lambed this year? What about crossing a day boundary (midnight) in birth dates of twins?

BUG Can't edit a lambing record to correct errors 

BUG Lambing buttons scrolling off screen if there are too many ID's on a given ewe.

BUG NO way to fix/add or adjust number of lambs weaned vs lambs born.

BUG Cannot handle grafted lambs or save data on bottle lambs not reared on the ewe.

INCOMPLETE Codon 136 and 154 data collection not implemented

FEATURE Add the lambing notes input

Added _FEATURE Add probable sire of the lambs when look up a ewe before selecting add a lamb_ Do this based on average gestation period for sheep. Added that as a preference to set up for future enhancements for other species. 