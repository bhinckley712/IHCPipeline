## Overview

This repository contains a MATLAB-based pipeline developed to analyze breast tissue biopsies using color segmentation. The project automates the quantification of three immunohistochemical markers:

- **SEMA7A**: Associated with tumor progression
- **CD68**: A marker for macrophages
- **PDPN**: Highlights lymphatic vessels

Using LAB color thresholding, blocked image processing, and customized masks, the script identifies and quantifies marker expression in segmented tissue regions. The pipeline is designed to assist in understanding the tumor microenvironment in postpartum breast tissue, offering reproducible and scalable analysis for histological studies.

This project is part of a capstone for the Modern Human Anatomy program at the University of Colorado, Denver, Anschutz Medical Campus.
## Repository Structure

This repository is organized to support image-based analysis of whole slide images (WSIs) using MATLAB. Below is an overview of the folder and file structure:

IHCPipeline/


├── SVS_Images/           Input folder for raw .svs files

├── Output_Structures/    Saves .mat structures containing masks, labels, MPP values

├── Output_Data/          Folder to export pixel analysis Excel data

├── functions/            Folder containing helper functions used in the Live Script

├── WSI_Analysis.mlx      Main MATLAB Live Script for slide processing

├── README.md             Project documentation

└── LICENSE               License file (e.g., MIT)

### Notes:
- `SVS_Images/` should contain the `.svs` file you want to analyze. Update the file name in the Live Script before running.
- All outputs will be saved to the corresponding `Output_.../` folders automatically when the script is run.
- The `Functions/` folder must be added to your MATLAB path for the analysis to work.

## Requirements

## How to Use

## Output

## Citation
