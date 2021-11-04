[slideToolKit](https://github.com/swvanderlaan/slideToolKit)<img align="right" height="200" src=https://github.com/swvanderlaan/slideToolKit/blob/master/images/slideToolKit_logo_print_transparent.png>
============

## Introduction

The devil's in the detail: ever larger biobanks and comprehensive genomics studies call for accurate, reproducible, and 'deep' phenotyping of a disease trait. Detailed analysis of histology is a powerful way of phenotyping human tissues. Microscope-assisted manual assessment of histological slides is time-consuming, liable to sampling variation, optical illusions, observer variation, and prone to human-error, which makes external validation cumbersome. Computerized quantification of digitized histological slides is often preferred as a more precise and reproducible, and sometimes more sensitive approach. Relatively few free toolkits are available for fully digitized microscopic slides, usually known as whole slide images (WSI).

We developed **slideToolKit** as a fast method to handle large quantities of low contrast whole slide images using advanced cell detecting (machine-learning) algorithms. At the core **slideToolKit** uses [CellProfiler](http://cellprofiler.org) to analyze the whole slide images efficiently. **slideToolKit** was developed for modern personal computers (macOS, Linux) and high-performance clusters (HPCs) and is available as an open-source project on [GitHub](https://swvanderlaan.github.io/slideToolKit/). **slideToolKit** provides a free, powerful and versatile collection of tools for automated feature analysis of whole slide images to create reproducible and meaningful phenotypic datasets for downstream analyses.

A typical [**slideToolKit** workflow](https://github.com/swvanderlaan/slideToolKit/blob/master/images/slideToolkit.workflow.png) consists of four consecutive steps: 
1.  Acquisition, whole slide images are collected, for example as `.ndpi`, `.TIF`, or `.svs` files, example with high-throughput pathology microscopy; if needed images are converted to `tiff`-files. 
2.  Preparation, files are organized into folders, renamed when necessary. 
3.  Masking, normalization, tiling, and normalization, creates multiple manageable tiles to count. 
4.  Analysis, tissue is analyzed and results are stored in a data set. 

<img align="center" width="640" height="503" src=https://github.com/swvanderlaan/slideToolKit/blob/master/images/slideToolkit.workflow.small.png>

_The slideToolKit workflow._ Using this method, two consecutive measurements of 303 slides showed an intraclass correlation of 0.99 ([Vrijenhoek J.E.P. _et al._](https://www.ncbi.nlm.nih.gov/pubmed/25541691)).


## This wiki
In this wiki you can find extensive instructions for _installation_ on different operating systems (CentOS 6+, Ubuntu and Mac OS X Mountain Lion+). We also provide a _quickstart_ instruction for a project, along with _detailed descriptions_ and _usage examples_ of the various tools provided for each step in the **slideToolKit** workflow. Questions and answers are collected through a FAQs that will fill-up over time.


## Citations

If you want to use our work, you should use one of these citations below. 
- Introduction to **slideToolKit** and it's usage.<br>
  Nelissen B.G.L., van Herwaarden J.A., Moll F.L., van Diest P.J., and Pasterkamp G. (2014) _SlideToolkit: An Assistive Toolset for the Histological Quantification of Whole Slide Images._ **PLoS One.** 2014 Nov 5;9(11):e110289. doi: 10.1371/journal.pone.0110289. [Direct link](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0110289).
- Analysis of **slideToolKit** the intraclass correlation.<br>
  Vrijenhoek J.E.P., Nelissen B.G.L., Velema E., Vons K., de Vries J.P.P.M., Eijkemans M.J.C., den Ruijter H.M., de Borst G.J., Moll F.L., and Pasterkamp G (2014) _High Reproducibility of Histological Characterization by Whole Virtual Slide Quantification; An Example Using Carotid Plaque Specimens._ **PLoS One**. 2014 Dec 26;9(12):e115907. doi: 10.1371/journal.pone.0115907. [Direct link](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0115907).
- Main ExpressScan paper providing a comprehensive analysis of 7 different stains through **slideToolKit**.<br>
  Mekke J.M., Sakkers T.R., Verwer M.C., van den Dungen N.A.M, Song Y., Miller C., Pasterkamp G., Mokry M., den Ruijter H.M., de Kleijn D.P.V., de Borst G.J., Haitjema S., and van der Laan S.W. _Glycophorin C in atherosclerotic plaque is associated with major adverse cardiovascular events after carotid endarterectomy_ preprint **medRxiv** 2021.07.15.21260570; doi: [https://doi.org/10.1101/2021.07.15.21260570](https://doi.org/10.1101/2021.07.15.21260570)