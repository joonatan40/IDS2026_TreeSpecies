# Tree species classification project using Sentinel-2 and EnMAP satellite images
**Course project for Introduction to Data Science (IDS 2026) Group 4D - Mirian Valk, Joonatan Kama, Martin Aavastik**

## Overview
Traditional methods for tree species identification require lots of manual labor and specialized expertise.
Our project addresses this challenge by implementing data science and machine learning techniques to compare two different satellite image providers for analyzing tree species.
The main question: **does the addition of EnMAP hyperspectral imagery give better tree class information than just using Sentinel-2?**

The framework of this project is based on Liis Lille's masters thesis: https://github.com/LiisL/TreeSpecies

- **Reference data:** the official Estonian forest registry vector data, downloaded via WFS.
- **Imagery:** Sentinel-2 L2A (Copernicus) and EnMAP hyperspectral scenes.
- **Study areas:** three 10 × 10 km areas: `pohja_eesti` (Northern-Estonia), `tartumaa` (Tartu County), `louna_eesti` (Southern-Estonia). All forest stands that are located in these areas.
- **Classes (7):** `MA`, `KS`, `KU`, `LV`, `LM`, `HB`, `MUU` (dominant tree species groups from the forest registry).
- **Baseline model:** Random Forest using stand-level average of Sentinel-2 features values and dominant species labels from the forest registry.

## Repository structure

```
.
├── data/                  # Input data and intermediate products (large files are git-ignored)
├── scripts/               # Python scripts (data download, clipping, ...)
├── DataImport.ipynb       # Data import and first exploration
├── IDS2026_HW07.ipynb     # Homework 07
├── IDS2026_HW10.ipynb     # Homework 10
├── TreeSpecies_RF.ipynb   # Final Random Forest models and evaluation
├── requirements.txt       # Python dependencies
└── README.md
```

## Method

1. Download forest registry stands for each study area and reproject to EPSG:3301.
2. Clip Sentinel-2 and EnMAP imagery to the bounding boxes of the study areas.
3. Extract mean spectral features from valid pixels within each forest stand, using a 10 m inner buffer to reduce boundary effects. Sentinel-2 features include 10 spectral bands and four vegetation indices (NDVI, NDRE, NDMI and NBR). EnMAP includes 2019 spectral bands.
4. Label each forest stand with its dominant tree species from the forest registry.
5. Prepare two datasets: Sentinel-2 only and Sentinel-2 combined with EnMAP. Split each dataset randomly into 70% training and 30% test data across the three study areas.
6. Train two Random Forest classifiers on each dataset:
   - **Flat Random Forest:** directly predicts the dominant tree species.
   - **Hierarchical Random Forest:** first predicts the tree group (coniferous, deciduous or other), then applies group-specific classifiers to predict the species.
7. Evaluate the models using accuracy, macro F1-score and balanced accuracy.

The Random Forest classifiers use 400 trees, a minimum leaf size of 2 and balanced class weights. Missing feature values are handled using median imputation. The hierarchical approach follows the [LiisL/TreeSpecies](https://github.com/LiisL/TreeSpecies) thesis repository.

## Results

The final experiment compares flat and hierarchical Random Forest classifiers using Sentinel-2 alone and combined Sentinel-2 and EnMAP features. The combined dataset contains 1,248 forest stands (873 training and 375 test samples).

| Model | Test stands | Accuracy | Macro F1 | Balanced accuracy |
|---|---:|---:|---:|---:|
| Sentinel-2 flat RF | 636 | 71.9% | 0.542 | 61.2% |
| Sentinel-2 hierarchical RF | 636 | 73.0% | **0.571** | **62.9%** |
| Sentinel-2 + EnMAP flat RF | 375 | 74.7% | 0.565 | 59.9% |
| Sentinel-2 + EnMAP hierarchical RF | 375 | **74.9%** | 0.569 | 60.0% |

The combined hierarchical model achieved the highest overall accuracy (74.9%), which was 1.9 percentage points higher than that of the Sentinel-2 hierarchical model. However, the Sentinel-2 hierarchical model achieved the highest macro F1-score and balanced accuracy.

The two feature configurations were evaluated on different test sets, so these differences cannot be attributed solely to the inclusion of EnMAP imagery.

### Per-class results for Sentinel-2 + EnMAP (hierarchical RF)

| Registry class | Test stands | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| MA (pine) | 121 | 0.760 | 0.785 | 0.772 |
| KS (birch) | 110 | 0.777 | 0.855 | 0.814 |
| KU (spruce) | 133 | 0.793 | 0.662 | 0.721 |
| LM (black alder) | 5 | 0.333 | 0.200 | 0.250 |
| HB (aspen) | 6 | 0.200 | 0.500 | 0.286 |

Pine, birch and spruce account for most of the dataset and achieved substantially higher F1-scores than the underrepresented species. Grey alder (LV) and other species (MUU) were absent from the test set. Macro F1 is calculated over the classes present in the test set.

The final modeling and evaluation code is in [TreeSpecies_RF.ipynb](TreeSpecies_RF.ipynb). The earlier geographical holdout experiment is documented in [Homework 10, Tasks 2 and 3](IDS2026_HW10.ipynb).

## Conclusion

The inclusion of EnMAP hyperspectral imagery was associated with only a marginal increase in overall classification accuracy. For the hierarchical models, neither macro F1-score nor balanced accuracy improved. The final results therefore suggest limited additional benefit from EnMAP data for dominant tree species classification in our study, although the different test sets prevent a definitive comparison.

Sentinel-2 imagery alone provided comparable classification performance. Class imbalance remains a major limitation, particularly for aspen and black alder. Future work should evaluate both feature configurations on identical forest stands, use spatially independent test areas and include more samples, especially of underrepresented species.

## Notes and limitations

- The full EnMAP dataset is too large to process on a laptop, so only a few diverse sub-areas are used for training, validation and testing.
- Forest registry labels describe the dominant species at stand level, so mixed stands and recent cuttings can introduce label noise.
- Random train/test splits may include spatially correlated stands, limiting conclusions about generalization to unseen areas.
- The scope is intentionally kept simple for a course project.

## Data sources and acknowledgements

- Estonian Land Board / Environment Agency forest registry (WFS)
- Copernicus Sentinel-2 (ESA)
- EnMAP (DLR / GFZ)
- [LiisL/TreeSpecies](https://github.com/LiisL/TreeSpecies) for the baseline methodology
