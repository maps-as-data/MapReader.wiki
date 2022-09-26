# MapReader: gold standard and outputs for that paper in GeoHumanities workshop in SIGSPATIAL 2022

## Introduction

MapReader’s GitHub: https://github.com/Living-with-machines/MapReader 

## Directory structure

```
MapReader_Data_SIGSPATIAL_2022
├── annotations
│   ├── maps
│   │   ├── map_100942121.png
│   │   ├── map_101027484.png
│   │   ├── map_101092903.png
│   │   ├── map_101093035.png
│   │   ├── map_101100977.png
│   │   ├── map_101101877.png
│   │   ├── map_101102105.png
│   │   ├── map_101428764.png
│   │   ├── map_101436270.png
│   │   ├── map_101439230.png
│   │   ├── map_101439245.png
│   │   ├── map_101445868.png
│   │   ├── map_101461531.png
│   │   ├── map_101580470.png
│   │   ├── map_101583335.png
│   │   ├── map_101590193.png
│   │   ├── map_101591201.png
│   │   ├── map_102184918.png
│   │   ├── map_102184969.png
│   │   ├── map_102186082.png
│   │   ├── map_102186544.png
│   │   ├── map_75475574.png
│   │   ├── map_75532960.png
│   │   ├── map_75650967.png
│   │   ├── map_75832309.png
│   │   ├── map_75834903.png
│   │   ├── map_75835362.png
│   │   ├── map_76131447.png
│   │   ├── map_76343971.png
│   │   └── map_99383316.png
│   ├── slice_meters_100_100
│   │   ├── test
│   │   ├── train
│   │   └── val
│   ├── test.csv
│   ├── train.csv
│   └── valid.csv
└── outputs
    ├── label_01_03
    │   ├── pred_01_03_all.csv
    │   ├── pred_01_03_keep_01_0250.csv
    │   ├── pred_01_03_keep_05_0500.csv
    │   └── pred_01_03_keep_10_1000.csv
    ├── label_02
    │   ├── pred_02_all.csv
    │   ├── pred_02_keep_01_0250.csv
    │   ├── pred_02_keep_05_0500.csv
    │   └── pred_02_keep_10_1000.csv
    ├── patches_all.csv
    ├── percentage
    │   └── pred_02_keep_1_250_01_03_keep_1_250_percentage.csv
    └── resources
        ├── StopsGB4paper.csv
        ├── analyze_outputs.ipynb
        └── six_inch4paper.json
```

Annotations

Describe each column:
Lat: center latitude of a patch

Outputs

Here, we provide the outputs in CSV format. These are the inference outputs from MapReader. To download the map images, we use tileserver, and you can use MapReader to retrieve them.

The metadata for each map is provided in this addressXXX.

Refer to one of the notebooks for a tutorial on downloading and patchifying the images.

Describe each column:

Credits and re-use terms 
Digitized maps

MapReader can retrieve maps from NLS (National Library of Scotland) via webservers. For all the digitized maps (retrieved or locally stored), please note the re-use terms:

Use of the digitised maps for commercial purposes is currently restricted by contract. Use of these digitised maps for non-commercial purposes is permitted under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC-BY-NC-SA) licence. Please refer to https://maps.nls.uk/copyright.html#exceptions-os for details on copyright and re-use license.

Metadata

We have provided some metadata files in on MapReader’s GitHub page (https://github.com/Living-with-machines/MapReader/tree/main/mapreader/persistent_data). For all these file, please note the re-use terms:

Use of the digitised maps for commercial purposes is currently restricted by contract. Use of these digitised maps for non-commercial purposes is permitted under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC-BY-NC-SA) licence. Please refer to https://maps.nls.uk/copyright.html#exceptions-os for details on copyright and re-use license.
Acknowledgements

This work was supported by Living with Machines (AHRC grant AH/S01179X/1) and The Alan Turing Institute (EPSRC grant EP/N510129/1). 
Living with Machines, funded by the UK Research and Innovation (UKRI) Strategic Priority Fund, is a multidisciplinary collaboration delivered by the Arts and Humanities Research Council (AHRC), with The Alan Turing Institute, the British Library and the Universities of Cambridge, East Anglia, Exeter, and Queen Mary University of London.

## Data creators




