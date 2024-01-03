`slideRename` is designed to display thumbnails from a list of given images and opens a terminal window for manual renaming. Users can interactively rename images by entering the new filename. The script ensures that the renaming process is done carefully, and it provides a manual intervention step to avoid overwriting existing files with the same name.

Two versions are available:

* This is a `bash` implementation. 
* This is a `python3` implementation which is much faster than the `bash` version.

Example usage:

```
python slideRename.py --input AE1234.SR.ndpi
```

Argument(s):

* `-i`, `--input` Provide a single WSI or list of WSIs. Required.

Optional argument(s):

* `-o`, `--outdir` Specifies the output directory for saving renamed images (default is the input image(s) directory). Optional.
* `-s`, `--suffix` Appends a suffix to the end of the file (no suffix is added by default). Optional.
* `-f`, `--force` Forces output even if it already exists. Optional.
* `-h`, `--help` Show this help message and exit. Optional.
