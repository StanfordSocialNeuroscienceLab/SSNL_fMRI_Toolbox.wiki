### Trying to install via Neurodebbian
1. Installing NeuroDebbian:
    * http://neuro.debian.net/
2. Making local files available on local machine
    * Devices --> Shared Folder Settings
    * The shared folder will be in /media/****
3. Install MRIQC
    * Note: You might have to install pip first (pip.pypa.io)
4. Arrange Data in BIDS Format, and check with BIDS validator
FAILED

### Trying to install locally
1. Install MRIQC: http://mriqc.readthedocs.io/en/latest/
2. Install FSL
3. ANTS (http://stnava.github.io/ANTs/)
    - ANTS is kind of a nightmare to install
    - The instructions are difficult to read, and it's difficult to even know where to look
    - My suggestion is to download the "install_anstr_packages.sh" script, try to install it, and each time it fails, install whatever is missing (e.g., using homebrew - brew install wget)
4. AFNI (https://afni.nimh.nih.gov/afni/)
3. 

