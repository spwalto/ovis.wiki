# Functionality
## TX2MON - Original Code
* Need socinfo, node0 and node1 raw files
 What are in these node# raw files? Where do they come from?
* Files are located in /sys/devices/platform/tx2mon/ directory
* Main function checks for user arguments:
    -h - help/usage)
    -d - Delay between samples taken (0.0001-.9999)
    -f - Output to csv file. Must provide output file name.
    -T - Display throttling
    -x - Display extra parameters ()
    -q - Only report the information once. No updating
    -t - Show the timestamp of the sample
   default: Display data at certain interval in interactive mode (does not save to csv file)
* Uses lseek() to read through the node# files.
## dstat.c
* Provides overview of ldmsd
* Finds and creates the metric sets and schemas by grabbing data from three structs : stat, io and statm
* Count of actively used mmalloc bytes.
## dstat.h
* Defines the list of structs (stat, io and statm) as well as the functions to parse each one
## dstat_parse.c
* Parses each file and utilizes structs defines in dstat.h