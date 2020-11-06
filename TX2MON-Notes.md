# MMAP Structure
1. Earlier versions used mmaped structure to user space mmap
2. Previously tried mmap die to kernel to user space mmap but system nodes were "panicking"
    > a. Could be handlers, regressions, etc.

    > b. Possibly revisit this and try again

# Keep schema integrity
1. Data structure from memory to ldms
2. Anything that's manual is a bad problem
3. Maintaining data structure read from sysdevice 

# Dynamically build a schema in ldms
1. Goal: Bridge the gap between structure and ldms - set of functions that build the schema on the fly
2. Building schema programmatically - understand tx2mon data structure (how many cores, etc)
3. Add items to the schema - individual fields/items (no names)
4. Helper functions that take each objects in the structure, create and remember schema entry, and build a table that use the appropriate helper function (based on uint16, etc.) 
5. Need variable length arrays (how many cores are active)

## Build a work table that gets executed every time sampler runs 
1. Start down a list to work through, start helper function, handlers, offset to datastructure (2 of them), # of valid entries in an array.
2. Build a worklist to execute with minimum overhead 
3. Helper function embodies data types
4. Sampler/dstat/dstat.c and helpers are a possible model to follow
5. get_throttle_cause: temp, power, or external implicit in code convert to string (message proc-hot from chassis or some such to reduce consumption is what external means)
6. Sampler needs to produce multiple sets (as with ibnet) possibly one per socket.

## Retest tx2mon data reopen needed or just seek. 
1. Check in tx2mon c code if they reopen or seek or close/open
# Additional Notes
1. Core values will stay in the system at the same index for the particular boot. **double check online**
2. tx2mon limit is 32 cores. Marvell cancelled all future tx2 parts 
5. Array of 6 where only the first 3 matter (core, temp freq). Tx2mon is not aware of which ones are important
6. freq_cpu may be a scalar instead of per-core: (do min/max?)
7. Email Andy Warner or Kevin Pedretti for additional information about tx2mon

