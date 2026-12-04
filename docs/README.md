# BioMorph — Biological Image Annotation & Nuclear Segmentation

## Project Overview

BioMorph is an independent scientific image annotation portfolio project demonstrating fluorescence microscopy image processing, nuclear segmentation, object identification and quantitative morphology measurement using Fiji/ImageJ.

The project focuses on converting raw biological microscopy imagery into structured, annotated scientific data suitable for computational biology and computer vision workflows.

## Annotation Results

### Original Microscopy Image

![Original Image](data/raw/FluorescentCells.tif)

### Annotated Nuclei

![Annotated Nuclei](results/nuclei_annotated.png)

### Segmentation Mask

![Segmentation](screenshots/07_cleaned_binary_mask.png)

### Quantitative Measurements

![Measurements](screenshots/08_particle_results.png)

## Project Objectives

- Identify cell nuclei in fluorescence microscopy images.
- Isolate relevant biological structures through fluorescence channel separation.
- Perform intensity-based image segmentation.
- Exclude unwanted image artefacts.
- Generate individual nuclear annotations and regions of interest (ROIs).
- Export structured scientific measurements.

## Tools and Techniques

- Fiji/ImageJ
- Fluorescence microscopy image analysis
- RGB channel separation
- Gaussian noise reduction
- Otsu thresholding
- Binary mask generation
- Watershed segmentation
- Particle-size filtering
- ROI annotation
- Morphological feature extraction
- CSV data export

## Image Processing Workflow

1. Import the fluorescence microscopy sample.
2. Separate the fluorescence channels.
3. Isolate the nuclear channel.
4. Apply Gaussian filtering.
5. Perform Otsu thresholding.
6. Generate a binary segmentation mask.
7. Remove non-biological instructional text.
8. Evaluate watershed segmentation.
9. Filter unwanted small particles.
10. Identify and count nuclei.
11. Generate ROI boundaries and numbered annotations.
12. Export morphological measurements and annotation outputs.

## Results

| Metric | Result |
|---|---:|
| Image resolution | 512 × 512 pixels |
| Detected nuclei | 6 |
| Total nuclear area | 5,797 px² |
| Mean nuclear area | 966.167 px² |
| Nuclear area fraction | 2.211% |
| Mean circularity | 0.884 |
| Mean solidity | 0.956 |
| Mean Feret diameter | 39.897 px |

Measurements are reported in pixel-based units, pending spatial calibration verification.

## Quality Assurance

- Preliminary visual count: 6 nuclei.
- Automated particle count: 6 nuclei.
- Count difference: 0.
- Unwanted instructional text excluded.
- Small bright artefact excluded through particle filtering.
- Individual nuclear regions exported using ROI Manager.

## Project Deliverables

- Processed microscopy images
- Binary segmentation masks
- Annotated nuclear images
- Individual ROI boundaries
- Structured CSV measurement dataset
- Summary statistics
- Image-processing workflow screenshots

## Applications

This project demonstrates foundational skills relevant to:

- Biological image annotation
- Scientific data labelling
- Microscopy image segmentation
- Object identification and counting
- Computer vision dataset preparation
- Scientific annotation quality control

## Dataset and Attribution

Source: FluorescentCells.tif, Fiji/ImageJ sample dataset.


## Limitations

This is an introductory computational image annotation project based on a single microscopy sample. It does not constitute clinical image analysis or hands-on laboratory experimentation. Count agreement does not establish pixel-level segmentation accuracy.

## Author

Ankit Raj Goyal

Scientific Image Annotation | Data Labelling | AI Training | Computational Biology