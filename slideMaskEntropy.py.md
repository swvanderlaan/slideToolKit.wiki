###### UPDATE THIS SECTION #####
###### Installation instructions for `slideMaskEntropy.py`:
`pip install numpy matplotlib scikit-image`

###### Usage of `slideMaskEntropy.py`:
We assume that `slideMask` has been run, but all the *.mask.png are of bad quality.

`for FILE in $(pwd)/*.macro.PNG ; do echo "* Processing [ "$FILE" ]..."; slideMaskEntropy.py "$FILE"; done`

https://github.com/swvanderlaan/slideEMask

https://github.com/swvanderlaan/slideNormalize