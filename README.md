# Tree species classification project from Sentinel-2 and ENMAP satellite time series
**Course project for Introduction to Data Science (IDS 2026) Group 4 - Mirian Valk, Joonatan Kama, Martin Aavastik**

## Overview
Traditional methods for tree species identification require lots of manual labor and specialized expertise.
Our project addresses this challenge by implementing data science and machine learning techniques to compare two different satellite image providers for analyzing tree species.
The main question: **does EnMAP hyperspectral imagery give better tree class information than Sentinel-2?**

The framework of this project is based on Liis Lille's masters thesis: https://github.com/LiisL/TreeSpecies

- **Reference data:** the official Estonian forest registry vector data, downloaded via WFS.
- **Imagery:** Sentinel-2 L2A (Copernicus) and EnMAP hyperspectral scenes.
- **Study areas:** three 10 × 10 km areas: `pohja_eesti`, `tartumaa`, `louna_eesti`.
- **Classes (7):** `MA`, `KS`, `KU`, `LV`, `LM`, `HB`, `MUU` (dominant tree species groups from the forest registry).
- **Baseline model:** random forest on Sentinel-2 pixels labelled with forest registry stands. `pohja_eesti` and `tartumaa` are used for training/testing, `louna_eesti` for validation.

## Repository structure

```
.
├── data/                  # Input data and intermediate products (large files are git-ignored)
├── scripts/               # Python scripts (data download, clipping, ...)
├── DataImport.ipynb       # Data import and first exploration
├── IDS2026_HW07.ipynb     # Homework 07
├── IDS2026_HW10.ipynb     # Homework 10
├── requirements.txt       # Python dependencies
└── README.md
```

## Method (Sentinel-2 baseline)

1. Download forest registry stands for each study area and reproject to EPSG:3301.
2. Clip Sentinel-2 scenes to the bounding boxes of the stand extracts.
3. Sample pixels inside stands and label them with the stand's dominant species class.
4. Train a random forest on `pohja_eesti` + `tartumaa`.
5. Validate on the spatially separate `louna_eesti` area.

The random forest setup follows the hierarchical RF approach of the [LiisL/TreeSpecies](https://github.com/LiisL/TreeSpecies) thesis repository.

## Results

> TODO: add accuracy / F1 per class, confusion matrix, and the Sentinel-2 vs EnMAP comparison.

## Notes and limitations

- The full EnMAP dataset is too large to process on a laptop, so only a few diverse sub-areas are used for training, validation and testing.
- Forest registry labels are stand-level, so pixel labels can be noisy (mixed stands, recent cuttings).
- The scope is intentionally kept simple for a course project.

## Data sources and acknowledgements

- Estonian Land Board / Environment Agency forest registry (WFS)
- Copernicus Sentinel-2 (ESA)
- EnMAP (DLR / GFZ)
- [LiisL/TreeSpecies](https://github.com/LiisL/TreeSpecies) for the baseline methodology
