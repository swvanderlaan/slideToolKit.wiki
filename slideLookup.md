`slideLookup` is designed to perform a whole-slide image (WSI) sample lookup (`--samples`) in a directory or 
a set of directories (`--dir`) containing WSI. By default, the script will look for the following directories: `CD14`, `CD3`, `CD31`, `CD34`, `CD3_CD56_NKT`, `CD42B`, `CD66b`, `CD68`, `CD8`, `CD86`, `EVG`, `FIBRIN`, `GLYCC`, `HE`, `HE-FIBRIN`, `HHIPL1`, `MPO`, `MT`, `SMA`, `SR`, `SR_POLARIZED`, `VONWILLEBRANDFACTOR`. These can be changed with the `--dir` flag.

Optionally, the found files can be copied (--copy) to another directory (--copy-dir). It provides extra 
information (--verbose) if requested.

The script is executed using `python slideLookup.py` from the command line. Users can provide sample codes
and directories as arguments. Optionally, they can specify whether to copy the found files and provide a
directory for copying. Extra information can be printed with the `--verbose` flag.

Example usage:
python slideLookup.py --samples AE4211 AE3422  --dir CD14 CD3 [options: --copy --copy-dir /home/user/Desktop/ --verbose]

Options:
--samples, -s       List of sample codes to look for in filenames. Required.
--dir, -d           List of directories to search for the samples. Required.
--study_type, -t    Specify the study type prefix, e.g., AE. Required.
--log, -l           Specify the log-filename which will be of the form [`study_type`.slideLookup.`log`]. Required.
--copy, -c          Copy the found files. Optional.
--copy_dir, -cd     Set directory to copy the found files. Optional.
--verbose, -v       Print extra information. Optional.
--version, -V       Print version. Optional.
--help, -h          Print help message. Optional.