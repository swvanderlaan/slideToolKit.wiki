`slideConvert ` 

You can mask parts of your image that you do not want to process. This program will use `convert` to create a mask for you, which you can later edit if needed. The mask is a layer within the original TIF file. The `slideToolKit` excludes real black in further processing (`color #000000`). Two new files will be created, on`e file.macro.p`ng, and one masked macro file (`file.mask.png`). Definitions of masking can be set with the `--mask-args` flag. A blur creates space between the mask and the tissue. A fuzz selects the background. A fuzz of 3% works well but fails on very light slides; a fuzz of 2% is might be too easy on the selection, 5% works on slides with a darkish background. Pipe the 'multiple folders at once' output into 'parallel' for parallel processing. For some slides, the virtual slide format is not known. For these instances, you need to run [`slideInfo`](https://github.com/swvanderlaan/slideToolKit/blob/master/slideInfo) to find the correct layer manually. When the mask layer is identified (approximately `2000x2000 pixels`), use the `--layer` flag.



**Example usage:**
```
./slideConvert --file AE1234.SR.ndpi
```

**Argument(s):**
- **`-f`, `--file`**
  - Specifies the digital slide file to be converted to the default output format (`.ome.tiff`). Required.

**Optional argument(s):**
- **`--bfconvert-args <arguments>`**
  - Allows the user to provide additional arguments for the `bfconvert` tool. Optional.
- **`--ignore-dependencies`**
  - Ignores missing dependencies, allowing the script to continue execution. Optional.
- **`-v`, `--version`**
  - Outputs version and license information. Optional.
- **`-h`, `--help`**
  - Displays a comprehensive help message with usage details, options, and examples. Optional.
