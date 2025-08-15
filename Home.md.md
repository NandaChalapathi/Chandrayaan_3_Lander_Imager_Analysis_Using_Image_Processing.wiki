# 🛰️ Lunar Terrain Analysis — Chandrayaan-3 Lander Imager (LIM)

A reproducible image processing pipeline for **lunar surface analysis** using **Chandrayaan-3 Lander Imager** (PDS4 format) datasets.  
This research applies **grayscale conversion**, **histogram equalization**, **Canny edge detection**, and **morphological processing** to extract and study surface features such as **craters, ridges, and rilles**.

---

## 📌 Overview
On **14 July 2023**, India launched the **Chandrayaan-3** mission, with its lander successfully transmitting high-resolution lunar images.  
This repository contains the **code, processed images, and analysis pipeline** for conducting a systematic study of these datasets.

- **Objective**: Enhance and detect lunar surface morphological features.
- **Data Source**: ISRO Science Data Archive — [PRADAN Portal](https://pradan.issdc.gov.in/).
- **Author**: Chalapathi Nanda  
  Department of Artificial Intelligence and Data Science,  
  GITAM (Deemed to be University), Bengaluru, India.

---

## 🧪 Methods Used
1. **Grayscale Conversion** – for removing color artifacts.
2. **Histogram Equalization** – for contrast enhancement.
3. **Canny Edge Detection** – for precise crater rim detection.
4. **Morphological Processing** – for noise removal and feature refinement.

## 📂 Repository Structure
The repository is organized to clearly separate **data**, **analysis scripts**. At the root level, the **README.md** file provides a detailed **project overview**, including **objectives**, **methodology**, and usage **instructions**. The data directory contains all **image datasets**, divided into raw for the original Chandrayaan-3 Lander Imager images and **processed** for the outputs generated from various image processing steps. Within processed, there are dedicated subfolders: **grayscale for grayscale converted images**, **equalized for histogram-equalized outputs**, **edges for Canny edge detection results**, and **morph for morphological processing results**. The notebooks directory holds **google colab notebooks** for each major processing step: **01_grayscale.ipynb** for grayscale conversion, **02_histogram_equalization.ipynb** for contrast enhancement, **03_canny_edges.ipynb** for edge detection, and **4_morphology.ipynb** for morphological image refinement. This structure ensures a logical, reproducible workflow, making it easy for researchers to follow and replicate the lunar terrain analysis process. 

## 📂 Dataset
The raw dataset consists of original Chandrayaan-3 Lander Imager (LI) images downloaded from the ISRO Science Data Archive (PRADAN) in PDS4 format. These files are unprocessed and preserve the original radiometric and geometric properties captured during the mission.
### How to Download:
1. Visit the ISRO Science Data Archive (PRADAN) portal: https://pradan.issdc.gov.in/
2. Create a free account or log in with your existing credentials.
3. Navigate to Mission → Chandrayaan-3 → Lander Payloads → Lander Imager (LI).
4. Select the required observation dates and image files (preferably Level-2 calibrated products).
5. Download the dataset in PDS4 format (.xml metadata + .img image file).
6. (Optional) Convert .img to standard formats such as .tif or .jpg using NASA’s PDS4 Viewer or ImageJ for easier processing.

***
