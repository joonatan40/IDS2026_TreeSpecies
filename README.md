# Tree species classification project using Sentinel-2 and ENMAP satellite images
**Course project for Introduction to Data Science (IDS 2026) Group 4D - Mirian Valk, Joonatan Kama, Martin Aavastik**

## Overview
Traditional methods for tree species identification require lots of manual labor and specialized expertise.
Our project addresses this challenge by implementing data science and machine learning techniques to compare two different satellite image providers for analyzing tree species.
The main question: **does the addition of EnMAP hyperspectral imagery give better tree class information than just using Sentinel-2?**

The framework of this project is based on Liis Lille's masters thesis: https://github.com/LiisL/TreeSpecies

- **Reference data:** the official Estonian forest registry vector data, downloaded via WFS.
- **Imagery:** Sentinel-2 L2A (Copernicus) and EnMAP hyperspectral scenes.
- **Study areas:** three 10 × 10 km areas: `pohja_eesti`, `tartumaa`, `louna_eesti`. All forest stands that are located in these areas.
- **Classes (7):** `MA`, `KS`, `KU`, `LV`, `LM`, `HB`, `MUU` (dominant tree species groups from the forest registry).
- **Baseline model:** random forest on Sentinel-2 pixels labelled with forest registry stands.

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
3. 
4. Sample pixels inside stands and label them with the stand's dominant species class.
5. Separate data into train and test samples (70-30).
6. Train a random forest on training dataset.
7. Validate on the test data.

The random forest setup follows the hierarchical RF approach of the [LiisL/TreeSpecies](https://github.com/LiisL/TreeSpecies) thesis repository.

## Preliminary results

We used North Estonia and Tartu county for model selection and held out South Estonia for the final test. All models were evaluated on the same 651 South Estonia forest stands with usable data from both sensors. The majority-class baseline always predicted birch (KS), the most common class in the training data.

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Majority-class baseline | 26.7% | 0.105 |
| Sentinel-2 random forest | 51.3% | 0.353 |
| EnMAP random forest | 53.6% | 0.374 |
| Sentinel-2 + EnMAP random forest | **55.9%** | **0.392** |

EnMAP alone scored 0.021 higher in macro F1 than Sentinel-2 alone. The combined model, selected using the two development areas, scored highest on this holdout. The test covers 53.3% of the available South Estonia stands and includes only one aspen stand, so performance in other areas and on rare species remains uncertain.

### Per-class results for Sentinel-2 + EnMAP

| Registry class | Test stands | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| HB (aspen) | 1 | 0.000 | 0.000 | 0.000 |
| KS (birch) | 174 | 0.840 | 0.241 | 0.375 |
| KU (spruce) | 236 | 0.493 | 0.610 | 0.545 |
| MA (pine) | 240 | 0.576 | 0.742 | 0.648 |

### Confusion matrix for Sentinel-2 + EnMAP

Rows show the forest registry class and columns show the predicted class. Entries are counts of forest stands.

| Registry class | Predicted HB | Predicted KS | Predicted KU | Predicted MA |
|---|---:|---:|---:|---:|
| HB | 0 | 0 | 1 | 0 |
| KS | 0 | 42 | 89 | 43 |
| KU | 0 | 4 | 144 | 88 |
| MA | 0 | 4 | 58 | 178 |

The modeling and evaluation code is in [Homework 10, Tasks 2 and 3](IDS2026_HW10-2.ipynb).

## Notes and limitations

- The full EnMAP dataset is too large to process on a laptop, so only a few diverse sub-areas are used for training, validation and testing.
- Forest registry labels are stand-level, so pixel labels can be noisy (mixed stands, recent cuttings).
- The scope is intentionally kept simple for a course project.

## Data sources and acknowledgements

- Estonian Land Board / Environment Agency forest registry (WFS)
- Copernicus Sentinel-2 (ESA)
- EnMAP (DLR / GFZ)
- [LiisL/TreeSpecies](https://github.com/LiisL/TreeSpecies) for the baseline methodology
