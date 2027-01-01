# Hybrid OOD Detection for Robust Open-Set Image File Fragment Classification

Code for the paper **“Hybrid OOD Detection for Robust Open-Set Image File Fragment Classification”** by Zhino Naghshbandi, Marziyeh Bayat and Mehdi Teimouri (University of Tehran).

A closed-set classifier is trained on four image formats (BMP, PNG, JPG, GIF). Three out-of-distribution (OOD) detectors then decide whether a 4,096-byte fragment belongs to a known format:

- **MSP** (maximum softmax probability)
- **Mahalanobis distance** in the penultimate feature space
- **POD**, the distance to reference samples of each class

Their decisions are combined by 1-of-3, 2-of-3 or 3-of-3 voting. Thresholds are calibrated on ID validation data only, so that macro-average ID recall equals r % (R-threshold(r), r = 75 to 95).

## Notebooks

| Notebook | What it does |
|---|---|
| `Train_RF_and_CRNN.ipynb` | Creates the 80/10/10 train/validation/test split, then trains and tests the Random Forest and the CRNN (ByteRCNN-based). |
| `Hybrid_OOD_Combined_Model.ipynb` | Fits the detectors, calibrates the R-thresholds and evaluates single detectors and k-of-3 voting. |

## Datasets

Please download each dataset from its source and cite its paper.

| Used for | Dataset | Download | Paper | Published fragment size |
|---|---|---|---|---|
| ID training and validation | ITC-MNP | [Mendeley Data](https://data.mendeley.com/datasets/r9b362tthp/1) | [Tavassoli et al., 2024](https://doi.org/10.1186/s13104-024-07034-w) | 4,096 bytes |
| ID test; OOD (WebP, BPG, FLIF, TIFF) | ITC-Image | [OSF](https://doi.org/10.17605/OSF.IO/YH3XP) | [Fakouri and Teimouri, 2019](https://doi.org/10.1186/s13104-019-4812-0) | 1,024 bytes |
| OOD (audio) | ITC-Audio | [OSF](https://doi.org/10.17605/OSF.IO/AHCYU) | [Khodadadi and Teimouri, 2019](https://doi.org/10.1186/s13104-019-4856-1) | 1,024 bytes |
| OOD (text) | ITC-Text | [OSF](https://doi.org/10.17605/OSF.IO/4N8RT) | [Mansouri Hanis and Teimouri, 2019](https://doi.org/10.1186/s13104-019-4837-4) | 1,024 bytes |
| Additional OOD (TIFF, HEIC, audio, text) | FiFTy | [IEEE DataPort](https://doi.org/10.21227/kfxw-8084) | [Mittal et al., 2021](https://doi.org/10.1109/TIFS.2020.3004266) | 512 and 4,096 bytes |

**Note:** the notebooks need 4,096-byte fragments in CSV format. The downloads are not in this CSV format, and this repository does not include conversion scripts.

## Citation

If you use this code, please cite our paper:

```bibtex
@unpublished{naghshbandi_hybrid_ood,
  title  = {Hybrid {OOD} Detection for Robust Open-Set Image File Fragment Classification},
  author = {Naghshbandi, Zhino and Bayat, Marziyeh and Teimouri, Mehdi},
  note   = {Manuscript under review}
}
```

## Contact

Mehdi Teimouri (corresponding author): mehditeimouri@ut.ac.ir
