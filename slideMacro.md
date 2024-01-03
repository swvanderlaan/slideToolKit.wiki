`slideMacro` is designed to extract macro images from whole-slide image files (e.g., `*.TIF`, `*.ndpi`). It allows users to specify the magnification level and additional options for displaying, saving, and handling the output.

Two versions are available:

* This is a `bash` implementation. 
* This is a `python3` implementation which is much faster than the `bash` version.


Example usage:

```
python slideMacro.py --input AE1234.SR.ndpi
```

Argument(s):
* `-i`, `--input` Specifies the input, which can be either a single image file, a directory containing files, or a wildcard pattern (_e.g._, `*.ndpi`). Required.
* `-l`, `--levels` Magnification level to extract, with '6' as level 6. Try: 6. Required.

Optional argument(s):
* `-o`, `--outdir` Output dir, default is present working directory. Optional.
* `-s`, `--suffix` Suffix to append to end of file, default is 'm' for thumbnail and '#' for a given level. Optional.
* `-t`, `--type` Output file type, default is png (which is slower), other options are tif. Optional.
* `-f`, `--force` Force output even if it exists. Optional.
* `-v`, `--verbose` While writing images also display image properties. Optional.
* `-h`, `--help` Show this help message and exit. Optional.
