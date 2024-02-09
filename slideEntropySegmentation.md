The slideEntropySegmentation script is designed to process whole-slide images (WSIs) of histologically stained samples. It utilizes EntropyMasker, an automated method, to create masks that differentiate between foreground (tissue) and background regions in the images.

Usage Instructions:
This script, named slideEntropySegmentation, utilizes EntropyMasker to generate a mask for a given whole-slide image (WSI). The resulting mask is saved in the specified masking directory.

To use this script, follow these steps:

Ensure you have Python 3 installed on your system.

Clone the EntropyMasker repository from https://github.com/CirculatoryHealth/EntropyMasker if you haven't already.

Navigate to the directory where the script is located.

Run the script using the following command:

css
Copy code
python slideEntropySegmentation.py --input_img path/to/image.ndpi --masks_dir path/to/masks/dir/
Replace path/to/image.ndpi with the path to your input image (should be a .ndpi or .tif file) and path/to/masks/dir/ with the directory where you want to save the generated mask image.

Version Information:
This script is version 1.0.0 of slideEntropySegmentation, last updated on 2024-01-019. It is developed by Tim S. Peters and Sander W. van der Laan. The script is provided under the MIT License, allowing users to modify, distribute, and use the software freely, subject to certain conditions. For more details, refer to the license text provided within the script or visit http://opensource.org/.

**Usage:**
```
python slideEntropySegmentation.py --input_img <path_to_input_image> --masks_dir <path_to_masks_directory>
```



Arguments:

- **`--input_img`**
   - Description: Specify the path to the input image (NDPI or TIF format).
   - Required: Yes
- **--masks_dir`**
   - Description: Specify the path to the directory where the generated mask image will be saved.
   - Required: Yes