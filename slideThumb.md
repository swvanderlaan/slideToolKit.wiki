`slideThumb` provides a command-line interface for extracting and optionally displaying thumbnails from whole-slide images. Users can customize various parameters, and the script includes helpful information about image properties and licensing. The thumbnail extraction is using `ImageMagick` (`bash`-version) or based on the `OpenSlide` library (`python`-version), and the script is designed to be flexible for different use cases.

Two versions are available:

* This is a `bash` implementation. 
* This is a `python3` implementation which is much faster than the `bash` version.

Example usage:

```
python slideThumb.py --input AE1234.SR.ndpi
```

Argument(s):

* `-i`, `--input` Provide a single WSI or list of WSIs. Required.

Optional argument(s):

* `-d`, `--display` Also show Thumbnail on display, default simply writes thumbnails. Optional.
* `-o`, `--outdir` Output dir, default is present working directory. Optional.
* `-s`, `--suffix` Suffix to append to end of file, default is 'thumb' for thumbnail. Optional.
* `-t`, `--type` Output file type, default is png (which is slower), other options are tif. Optional.
* `-f`, `--force` Force output even if it exists. Optional.
* `-v`, `--verbose` While writing images also display image properties. Optional.
* `-h`, `--help` Show this help message and exit. Optional.
