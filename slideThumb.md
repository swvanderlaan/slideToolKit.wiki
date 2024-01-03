`slideThumb.py` provides a command-line interface for extracting and optionally displaying thumbnails from whole-slide images. Users can customize various parameters, and the script includes helpful information about image properties and licensing. The thumbnail extraction is based on the OpenSlide library, and the script is designed to be flexible for different use cases.

Example usage:

```
python slideThumb.py --bdate 1983-05-13 [options --verbose]
```


Options:


* -d, --display Also show Thumbnail on display, default simply writes thumbnails. Required.
* -o OUTDIR, --outdir Output dir, default is present working directory. Required.
* -s SUFFIX, --suffix Suffix to append to end of file, default is 'thumb' for thumbnail.
* -t TYPE, --type Output file type, default is png (which is slower), other options are tif.
* -f, `--force` Force output even if it exists.
* `-v`, `--verbose` While writing images also display image properties. Optional.
* `-h`, `--help` Show this help message and exit. Optional.
