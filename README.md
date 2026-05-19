# PADS Mamba-TabPFN analysis code

This repository contains the analysis notebook for:

**A Comparative Deep and Machine Learning Study for the Differential Diagnosis of Parkinson’s Disease and Essential Tremor Using Smartwatch Data**

The notebook performs preprocessing of the PADS smartwatch dataset, Mamba-based temporal feature extraction, TabPFN classification, cross-validation, and result generation.

## Environment

Notebooks were developed and tested in Google Colab.

For local execution, install the minimal dependencies with:
```
pip install -r requirements.txt
```
The full Colab environment is not pinned because Colab includes many preinstalled platform-specific packages unrelated to this analysis.

## Data

The PADS dataset is not redistributed in this repository. Download PADS version 1.0.0 from PhysioNet, following the instructions on the site.

## Usage

1. Download the PADS dataset from PhysioNet.
2. Open the notebook (recommended in Google Colab) and install dependancies.
3. Set `DATA_DIR` variable in relevant notebooks to refer to your location of the dataset copy.
4. Run the notebook cells in order.

## License

This repository is licensed under the MIT License.

The PADS dataset is not redistributed and must be obtained from PhysioNet under its own licence.

TabPFN is used as an external dependency and is governed by its own licence. This repository does not redistribute TabPFN model weights.
