## BIDS Format
* http://bids.neuroimaging.io/

## MRIQC
### Trying to install via Neurodebbian
1. Installing NeuroDebbian:
    * http://neuro.debian.net/
2. Making local files available on local machine
    * Devices --> Shared Folder Settings
    * The shared folder will be in /media/****
3. Install MRIQC
    * Note: You might have to install pip first (pip.pypa.io)
    * If you get "_posixsubprocess.c:3:20: fatal error: Python.h: No such file or directory" error, you have to install python-dev: https://www.raspberrypi.org/forums/viewtopic.php?f=32&t=144394
4. Arrange Data in BIDS Format, and check with BIDS validator
5. ST0OPPED HERE

### Trying to install locally
1. Install MRIQC: http://mriqc.readthedocs.io/en/latest/
2. Install FSL
3. Install AFNI (https://afni.nimh.nih.gov/afni/)
    * https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/background_install/install_instructs/steps_mac.html
    * https://afni.nimh.nih.gov/pub/dist/HOWTO/howto/ht00_inst/html/mac_10.78.html
5. Install ANTs
    * https://brianavants.wordpress.com/2012/04/13/updated-ants-compile-instructions-april-12-2012/ 
    * see also ants notes here to figure out how to set path correctly: http://miykael.github.io/nipype-beginner-s-guide/installation.html
6. Turns out there are other dependencies (e.g., nipype, nilearn) - so make sure you install them/upgrade older versions.
7. Great, they need the developer version of nipype - at this point, I'm giving up and writing an email to Oscar