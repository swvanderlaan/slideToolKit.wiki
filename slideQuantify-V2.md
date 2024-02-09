**Description:**<br>
This script facilitates the quantification process for a specified stain within a given project directory. It operates within a SLURM-based environment.

- **Written by:** Sander W. van der Laan; Tim Bezemer; Tim van de Kerkhof; Yipei Song; Tim S. Peters
- **E-mail:** s.w.vanderlaan-2@umcutrecht.nl
- **Last update:** 2024-01-04
- **Version:** 2.1.3

**Usage:**
```
./slideQuantify.sh [STAIN] [PIPELINE] [PROJECTDIR] [PROCESSFILE] [OUTPUTFILENAME] [EMAIL] [MAILSETTING] [PATCHSIZE] [OUTPUTDOWN] [MASKSDIR]
```

**Example Usage:**
```
./slideQuantify.sh FIBRIN FIBRIN.cppipe /path/to/project /path/to/processfile.txt Image.csv user@example.com FAIL 2000 1 /path/to/masks
```


**Arguments:**
- **STAIN**
  - Description: Name of the stain as it appears in the filenames.
  - Required: Yes
- **PIPELINE**
  - Description: Path to the CellProfiler pipeline.
  - Required: Yes
- **PROJECTDIR**
  - Description: Path to the working directory, where all the image-subdirectories are located.
  - Required: Yes
- **PROCESSFILE**
  - Description: Path to the file containing the study numbers to process.
  - Required: Yes
- **OUTPUTFILENAME**
  - Description: Output filename where the CellProfiler results are stored (delimiter assumed to be '_').
  - Required: Yes
- **EMAIL**
  - Description: Email address to send aborted/error jobs to.
  - Required: Yes
- **MAILSETTING**
  - Description: Specify when to send emails for job status updates (options: BEGIN, END, FAIL, ALL, NONE).
  - Required: Yes
- **PATCHSIZE**
  - Description: Size of the tiles in pixels.
  - Required: No
  - Default Value: 2000
- **OUTPUTDOWN**
  - Description: Down-sampling number to indicate the magnification to use.
  - Required: No
  - Default Value: 1
- **MASKSDIR**
  - Description: Path to the optional masks directory of given images.
  - Required: No