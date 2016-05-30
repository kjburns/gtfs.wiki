Welcome to the gtfs wiki!

Currently, this is a partially-completed, read-only implementation of the General Transit Feed Specification.
The spec can be found [here](https://developers.google.com/transit/gtfs/).

For current progress, please see 'dev flowchart.ods' in the repo. If you add support for a new file, please update the spreadsheet by highlighting the relevant area in yellow.

As of the time this was written, this code will read a complete file with the exception of the following files:
* fare_attributes.txt
* fare_rules.txt
* frequencies.txt
* feed_info.txt

Implementation of these files is desirable, but I must move on to other things for now.