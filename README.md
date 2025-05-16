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
- `WSI_Analysis.mlx` — Main Live Script
- `functions/` — Custom MATLAB function files
- `SVS_Images/` — Drop your `.svs` image files here
- `Output_Structures/` — Saved `.mat` structures (masks, labels, metadata)
- `Output_Data/` — Aggregated tabular results or Excel exports
- `Output_Masks/` — Individual mask files
- `Output_Labels/` — Individual label map files

### Notes:
- `SVS_Images/` should contain the `.svs` file you want to analyze. Update the file name in the Live Script before running.
- All outputs will be saved to the corresponding `Output_.../` folders automatically when the script is run.
- The `Functions/` folder must be added to your MATLAB path for the analysis to work.

## Requirements
This pipeline was developed and tested using:

- **MATLAB R2024b** (MathWorks, Natick, MA)
  - Required Toolboxes:
    - **Image Processing Toolbox**
    - **Parallel Computing Toolbox** (for GPU-accelerated operations)
- **Operating System:** Windows 11 Pro (64-bit)
- **Hardware (recommended):**
  - Processor: Intel® Core™ i7 or equivalent
  - Memory: 32 GB RAM or higher
  - GPU: Dedicated GPU recommended (e.g., NVIDIA® RTX series) for efficient WSI processing

> ⚠️ While the script can run on lower-spec systems, processing high-resolution SVS files is significantly faster on machines with ample RAM and dedicated GPUs.

Make sure the repository folder structure is set up within the repository root before running the script

## How to Use
## How to Use

1. **Place your `.svs` file(s)** into the `SVS_Images/` folder.
   - Only one file is processed at a time.
   - Update the filename reference in `WSI_Analysis.mlx` to match your image name.

2. **Open the Live Script in MATLAB**  
   You can open the main script directly by clicking the link below (if MATLAB is installed):

   [![Open In MATLAB Online](https://img.shields.io/badge/Open%20in-MATLAB%20Online-orange?logo=Mathworks)](https://matlab.mathworks.com/open/github.com/YourUsername/YourRepoName/blob/main/WSI_Analysis.mlx)

   > 💡 This uses MATLAB’s `matlab:` URI scheme to open the script from GitHub in your local MATLAB install.

3. **Run the script** section by section  
   - The script is organized with descriptive headings and comments.
   - Most functions are modular and can be run independently for testing.

4. **Check the outputs**  
   - After running, MATLAB saves all results automatically to the appropriate `Output_.../` folders:
     - Masks and labels are stored as `.mat` structures
     - Aggregated quantification data is stored in `.mat` or `.xlsx` format

5. **Adjust parameters as needed**  
   - Thresholding values, region inclusion criteria, and analysis settings can be modified within the script and/or the function files.



## Output
