Welcome to the gtfs wiki!

**Read this: ** A breaking change is coming soon. Currently, the library uses GregorianCalendar for timekeeping; all references to GregorianCalendar are being eliminated due to that class's cantankerousness; instead, the classes in java.time will be used. I hope to have this update committed by 2016-06-05. ~kjb

Currently, this is a partially-completed, read-only implementation of the General Transit Feed Specification.
The spec can be found [here](https://developers.google.com/transit/gtfs/).

For current progress, please see 'dev flowchart.ods' in the repo. If you add support for a new file, please update the spreadsheet by highlighting the relevant area in yellow.

As of the time this was written, this code will read a complete file with the exception of the following files:
* fare_attributes.txt
* fare_rules.txt
* frequencies.txt
* feed_info.txt

Implementation of these files is desirable, but I must move on to other things for now.