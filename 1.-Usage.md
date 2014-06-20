
Get help on usage:

```
$ firith.rb -h

Usage: firith.rb -[HV?abchluvxA:E:M:P:R:S:X:d:e:i:m:o:p:q:r:s:t:w:z:]

-V:          Display version information
-h:          Display usage information
-v:          Verbose output
-b:          Test mode (don't perform downloads)
-m all:      Display firmware information for all machines
-M all:      Download firmware patch for all models from MOS (Requires Username and Password)
-z all:      Display firmware zip file contents for all models
-t all:      Display TFTP file for all models
-d all:      Display firmware information for all disks
-e all:      Display firmware information for all Emulex HBAs
-E all:      Download firmware patch for all Emulex HBAs
-q all:      Display firmware information for all Qlogic HBAs
-X all:      Display firmware information for all M Series
-s TERM:     Search for a term
-m MODEL:    Display firmware information for a specific model (eg. X2-4)
-M MODEL:    Download firmware patch for a specific model (eg. X2-4) from MOS (Requires Username and Password)
-z MODEL:    Display firmware zip file contents for a specific model (eg. X2-4)
-t MODEL:    Display TFTP file for a specfic model (e.g. T5440)
-d MODEL:    Display firmware information for a specific model of disk (eg. MAW3300FC)
-e MODEL:    Display firmware information for a specific model of Emulex HBA (eg. SG-XPCIEFCGBE-E8-Z)
-E MODEL:    Download firmware patch for a specific model of Emulex HBA
-q MODEL:    Display firmware information for a specific model of Qlogic HBA (eg. SG-XPCIEFCGBE-Q8-Z)
-X MODEL:    Display firmware information for specific M Series model (e.g. M3000)
-i FILE:     Open a locally saved HTML file for processing rather then fetching it
-p PATCH:    Download a patch from MOS (Requires Username and Password)
-r PATCH:    Download README for a patch from MOS (Requires Username and Password)
-R PATCH:    Download README for a patch from MOS (Requires Username and Password) and send to STDOUT
-P SEARCH:   Search patchdiag.xref (Solaris 10 and earlier)
-w WORK_DIR: Set work directory (Default is ~/.goofball)
-c:          Output in CSV format (default text)
-x:          Download patchdiag.xref
-l:          Only show latest firmware versions (used with -m and -u)
-Y:          Update patch archive
-S RELEASE:  Set Solaris release (used with -Y)
-A ARCH:     Set architecture (used with -Y)
-o FILE:     Open a file for writing
-u:          Process SRU Information (Solaris 11)
-H:          Delete temporary HTML files
```
