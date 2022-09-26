# Gold standards and outputs

## Introduction

- MapReader’s GitHub: https://github.com/Living-with-machines/MapReader 
- Zenodo link for gold standards and outputs: XXX

## Directory structure

```
MapReader_Data_SIGSPATIAL_2022
├── README
├── annotations
│   ├── maps
│   │   ├── map_100942121.png
│   │   ├── ...
│   │   └── map_99383316.png
│   ├── slice_meters_100_100
│   │   ├── test
│   │   │   ├── patch-...PNG
│   │   │   ├── ...
│   │   │   └── patch-...PNG
│   │   ├── train
│   │   │   ├── patch-...PNG
│   │   │   ├── ...
│   │   │   └── patch-...PNG
│   │   └── val
│   │       ├── patch-...PNG
│   │       ├── ...
│   │       └── patch-...PNG
│   ├── test.csv
│   ├── train.csv
│   └── valid.csv
└── outputs
    ├── label_01_03
    │   ├── pred_01_03_all.csv
    │   ├── pred_01_03_keep_01_0250.csv
    │   ├── pred_01_03_keep_05_0500.csv
    │   └── pred_01_03_keep_10_1000.csv
    ├── label_02
    │   ├── pred_02_all.csv
    │   ├── pred_02_keep_01_0250.csv
    │   ├── pred_02_keep_05_0500.csv
    │   └── pred_02_keep_10_1000.csv
    ├── patches_all.csv
    ├── percentage
    │   └── pred_02_keep_1_250_01_03_keep_1_250_percentage.csv
    └── resources
        ├── StopsGB4paper.csv
        └── six_inch4paper.json
```

## annotations

In `MapReader_Data_SIGSPATIAL_2022/annotations` directory, there are three CSV files, namely `train.csv`, `valid.csv` and `test.csv`. These files have two columns:

```
image_id,label
slice_meters_100_100/train/patch-1390-3892-1529-4031-#map_101590193.png#.PNG,0
slice_meters_100_100/train/patch-1716-3960-1848-4092-#map_101439245.png#.PNG,0
...
```

- `image_id`: path to each labelled patch. For example in `slice_meters_100_100/train/patch-1390-3892-1529-4031-#map_101590193.png#.PNG`:
    - `slice_meters_100_100/train`: directory where the patch is stored.
    - `patch-1390-3892-1529-4031-#map_101590193.png#.PNG` has two parts itself: `patch-1390-3892-1529-4031` is the patch name which is extracted from `map_101590193.png` map sheet.
- `label`: label assigned to each patch by an annotator.
    - Labels: 0: no [building or railspace]; 1: railspace; 2: building; and 3: railspace and [non railspace] building.

## outputs

The `outputs` directory is as follows:

```
└── outputs
    ├── label_01_03
    │   ├── pred_01_03_all.csv
    │   ├── pred_01_03_keep_01_0250.csv
    │   ├── pred_01_03_keep_05_0500.csv
    │   └── pred_01_03_keep_10_1000.csv
    ├── label_02
    │   ├── pred_02_all.csv
    │   ├── pred_02_keep_01_0250.csv
    │   ├── pred_02_keep_05_0500.csv
    │   └── pred_02_keep_10_1000.csv
    ├── patches_all.csv
    ├── percentage
    │   └── pred_02_keep_1_250_01_03_keep_1_250_percentage.csv
    └── resources
        ├── StopsGB4paper.csv
        └── six_inch4paper.json
```

Starting with:

```
└── outputs
    ├── patches_all.csv
```

The file `patches_all.csv` has the following columns:

```
center_lat,center_lon,pred
52.61260776720805,-0.4332298620423274,0
52.61260776720805,-0.4317696642519822,0
...
```

in which:

- **center_lon**: longitude of the patch center
- **center_lat**: latitude of the patch center
- **pred**: predicted label for the patch

⚠️ : this file has the results for 30,490,411 patches used in the MapReader paper.

---

Next, we look at:

```
└── outputs
    ├── label_01_03
    │   ├── pred_01_03_all.csv
    │   ├── pred_01_03_keep_01_0250.csv
    │   ├── pred_01_03_keep_05_0500.csv
    │   └── pred_01_03_keep_10_1000.csv
```

The file `pred_01_03_all.csv` contains the following columns:

```
,center_lon,center_lat,pred,conf,mean_pixel_RGB,std_pixel_RGB,mean_pixel_A,image_id,parent_id,pub_date,url,x,y,z,opening_year_quicks,closing_year_quicks,dist2quicks
0,-0.4011055106547341,52.61260776720805,1,0.9898980855941772,0.8450341820716858,0.1668068021535873,1.0,patch-3014-0-3151-137-#map_100890251.png#.PNG,map_100890251.png,1902,https://maps.nls.uk/view/100890251,3880925.8529841416,-27169.29919979412,5044483.051365171,1867,1929,1121.9150481268305
1,-0.399645312864389,52.61260776720805,1,0.9999995231628418,0.823089599609375,0.1925655305385589,1.0,patch-3151-0-3288-137-#map_100890251.png#.PNG,map_100890251.png,1902,https://maps.nls.uk/view/100890251,3880926.544140446,-27070.392789791513,5044483.051365171,1867,1929,1113.0714735200893
...
```

- **center_lon**: longitude of the patch center
- **center_lat**: latitude of the patch center
- **pred**: predicted label for the patch
- **conf**: model confidence
- **mean_pixel_RGB**: mean pixel intensities, using all three channels
- **std_pixel_RGB**: standard deviations of pixel intensities, using all three channels
- **mean_pixel_A**: mean pixel intensities of alpha channel
- **image_id**: patch ID
- **parent_id**: ID of the map sheet from which the patch was extracted
- **pub_date**: publication date of the map sheet from which the patch was extracted
- **url**: URL of the map sheet from which the patch was extracted
- **x, y, z**: to compute distances (using k-d tree)
- **opening_year_quicks**: Date when the railway station first opened
- **closing_year_quicks**: Date when the railway station last closed,
- **dist2quicks**: distance to the closest StopsGB in meters.

---

The other files in `outputs/label_01_03` have the same columns as `pred_01_03_all.csv` (described above). The difference is:

- `pred_01_03_all.csv`: all patches predicted as labels 1 (railspace) or 3 (railspace and [non railspace] building).
- `pred_01_03_keep_01_0250.csv`: similar to `pred_01_03_all.csv` except that we removed those patches that had no other neighboring patches with the same label within a radius of 250 meters. Note 01 and 0250 in the name. 01 means one neighboring patch and 0250 means 250 meters.
- `pred_01_03_keep_05_0500.csv`: similar to `pred_01_03_all.csv` except that we removed those patches that had less than five neighboring patches with the same label within a radius of 500 meters.
- `pred_01_03_keep_10_1000.csv`: similar to `pred_01_03_all.csv` except that we removed those patches that had less than ten neighboring patches with the same label within a radius of 1000 meters.

---

Next, these files:

```
    ├── label_02
    │   ├── pred_02_all.csv
    │   ├── pred_02_keep_01_0250.csv
    │   ├── pred_02_keep_05_0500.csv
    │   └── pred_02_keep_10_1000.csv
```

Are the same as the files described above for `label_01_03` except for label 02 (i.e., building).




Here, we provide the outputs in CSV format. These are the inference outputs from MapReader. To download the map images, we use tileserver, and you can use MapReader to retrieve them.

The metadata for each map is provided in this addressXXX.

Refer to one of the notebooks for a tutorial on downloading and patchifying the images.

Describe each column:

## Credits and re-use terms 

### Digitized maps

MapReader can retrieve maps from NLS (National Library of Scotland) via webservers. For all the digitized maps (retrieved or locally stored), please note the re-use terms:

Use of the digitised maps for commercial purposes is currently restricted by contract. Use of these digitised maps for non-commercial purposes is permitted under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC-BY-NC-SA) licence. Please refer to https://maps.nls.uk/copyright.html#exceptions-os for details on copyright and re-use license.

### Metadata

We have provided some metadata files in on MapReader’s GitHub page (https://github.com/Living-with-machines/MapReader/tree/main/mapreader/persistent_data). For all these file, please note the re-use terms:

Use of the digitised maps for commercial purposes is currently restricted by contract. Use of these digitised maps for non-commercial purposes is permitted under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (https://creativecommons.org/licenses/by-nc-sa/4.0/) (CC-BY-NC-SA) licence. Please refer to https://maps.nls.uk/copyright.html#exceptions-os for details on copyright and re-use license.

## Acknowledgements

This work was supported by Living with Machines (AHRC grant AH/S01179X/1) and The Alan Turing Institute (EPSRC grant EP/N510129/1). 
Living with Machines, funded by the UK Research and Innovation (UKRI) Strategic Priority Fund, is a multidisciplinary collaboration delivered by the Arts and Humanities Research Council (AHRC), with The Alan Turing Institute, the British Library and the Universities of Cambridge, East Anglia, Exeter, and Queen Mary University of London.