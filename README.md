## Overview

This repository contains a MATLAB-based pipeline developed to analyze breast tissue biopsies using color segmentation. The project automates the quantification of three immunohistochemical markers:

- **SEMA7A**: A biomarker for Postpartum breast cancer recurrence
- **CD68**: A marker for macrophages
- **PDPN**: Highlights lymphatic vessels

Using LAB color thresholding, blocked image processing, and customized masks, the script identifies and quantifies marker expression in segmented tissue regions. The pipeline is designed to assist in understanding the tumor microenvironment in postpartum breast tissue, offering reproducible and scalable analysis for histological studies.

Although designed and tested on breast tissue, the repsitory can be used and modified for an variety of IHC studies and markers. Included is a single marker analysis and multi-marker analysis for modification. 

## Repository Structure

This repository is organized to support image-based analysis of whole slide images (WSIs) using MATLAB. Below is an overview of the folder and file structure:

IHCPipeline/
- `WSI_Analysis.mlx` — Main Live Script
- `functions/` — Custom MATLAB function files
- `SVS_Images/` — Drop your `.svs` image files here (Or save them in an accessible location/hardrive)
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

- **MATLAB R2026b** (MathWorks, Natick, MA)
  - Required Toolboxes:
    - **Image Processing Toolbox**
    - **Parallel Computing Toolbox** (for GPU-accelerated operations)
- **Operating System:** Windows 11 Pro (64-bit)
- **Hardware (recommended):**
  - Processor: Intel® Core™ i7 or equivalent
  - Memory: 32 GB RAM or higher
  - GPU: Dedicated GPU recommended (e.g., NVIDIA® RTX series) for efficient WSI processing

> While the script can run on lower-spec systems, processing high-resolution SVS files is significantly faster on machines with ample RAM and dedicated GPUs.

Make sure the repository folder structure is set up within the repository root before running the script

## How to Use

1. **Place your `.svs` file(s)** into the `SVS_Images/` folder, or location of choice.
   - Only one file is preprocessed and annotated at a time. After preprocessing each slide, it will be saved as a structure and all preprocessed slides will be processed subsequently. 
   - Update the filename reference in `WSI_Analysis.mlx` to match your image name.

2. **Open the Live Script in MATLAB**  
   You can open the main script directly by clicking the link below:

 [![Open in MATLAB Online](https://www.mathworks.com/images/responsive/global/open-in-matlab-online.svg)](https://matlab.mathworks.com/open/github/v1?repo=bhinckley712/IHCPipeline&file=WSI_Analysis.mlx)

3. **Run the script** section by section  
   - Each section is annotated to guide you through:
     - Preprocessing: Thresholding, Annotating, and Masking
     - Processing: Tissue segmentation, Label creation, Quantification and data export

4. **Check the outputs**  
   - After running, MATLAB saves all results automatically to the appropriate `Output_.../` folders:
     - Masks and labels are stored as `.mat` structures
     - Aggregated quantification data is stored in `.mat` or `.xlsx` format

5. **Adjust parameters as needed**  
   - Thresholding values, region inclusion criteria, and analysis settings can be modified within the script and/or the function files.

## Output
When you run the pipeline, several outputs are generated and saved automatically in their respective folders:

- **Output_Structures/**  
  Saved MATLAB `.mat` files containing structures for each slide, including masks, label maps, and metadata. These structures enable easy reloading and further analysis without reprocessing raw images.

- **Output_Masks/**  
  Individual mask files representing segmented tissue regions or markers, useful for visualization or further image processing.

- **Output_Labels/**  
  Label maps that assign region IDs and annotations within the images, aiding quantification and region-specific analysis.

- **Output_Data/**  
  Aggregated tabular data exported as `.mat` and `.xlsx` files summarizing quantified marker expression, cell counts, and region statistics. This data can be used for statistical analysis or plotting.

### Notes:
- File names correspond to the original slide names to keep outputs organized.
- You can load `.mat` files directly in MATLAB to inspect or extend analysis.
- For visualization, masks and labels can be imported into MATLAB's Image Viewer or other compatible software.
