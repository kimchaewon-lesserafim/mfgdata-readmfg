# readmfg tool implementation

This tool can be used to read the Secured Manufacturing Data (MFG_DATA).
The confluence page with more explanation: To be created...

## Functionality:
- Parse a MFG .dts and create a linked list with all the fields

Features that could be implemented:
- [] Add support for Read Write MFG
- [] Add global signature support
- [] Reading from mtd device
- [] Support hex2bin (if necessary)
- [] Add Support for blacklisted items

## Test with valgrind
When you want to perform a manual test with valgrind for memory leaks. You need a couple of things.

Valgrind needs to be enabled on the box in the make menuconfig!
For example on the WCN board, you can find the information on how to use valgrind on [this confluence page](https://confluence.softathome.com/pages/viewpage.action?pageId=438995929#Tips&Tricks-UsingValgrindonWNC).

When debug symbols are required (easier to trace memory leaks). It is necessary to add `-ggdb3` to the CFLAGS of the [src/Makefile](src/Makefile). For example at line 4.