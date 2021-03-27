## Overview

LAND is programmed in Matlab. To speed up processing some functions are implemented in C++. As input it takes single molecule coordinates provided in a .mat file. These coordinates can be obtained with any localization software that generates a list of coordinates from the raw SMLM image stack (overview of  available software packages: http://bigwww.epfl.ch/smlm/software/index.html). However, there format might be different from LAND's input format so that a conversion might be necessary. For 2D raw data, [ILE](https://github.com/Jan-NM/ILE) can be used to directly obtain the input format of LAND.

### Input and Output Format
Input data should be in contained in a numeric n _x_ 12 .mat file. Each row (n) should correspond to a single molecule signal. The columns should be ordered in the following way:

    column 2/3/11 = x/y/z-position
    column 4/5/12 = x/y/z-localization precision
    column 9      = frame number

The remaining columns can be filled with zeros. If the data does not contain any localization precisions or z-positions (i.e. 2D data), these columns should be also filled with zeros.

Outputs are saved as .mat file. A detailed explanation of the design of the software is given in ??.

## Requirements
To run LAND the following programs and toolboxes are required:
- Matlab R2014b or newer
  - Statistics and Machine Learning Toolbox
  - Image Processing Toolbox
- External dependencies:
  - [multiWaitbar](https://de.mathworks.com/matlabcentral/fileexchange/26589-multiwaitbar-label-varargin)
  - (optional) [ataiya/kdtree](https://github.com/ataiya/kdtree)

A copy of multiWaitbar is included in this distribution, a separate download and installation is not necessary. For faster computation LAND’s algorithm utilize a k-d tree included in Matlab’s Statistics and Machine Learning Toolbox. Since it’s performance is quite low we recommend to install Andrea Tagliasachhi’s kdtree. 

Hardware:
Beside the minimum system requirements to run Matlab, a minimum of 8 GByte RAM are recommended.
