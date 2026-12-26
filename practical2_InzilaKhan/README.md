# Practical 2: RGB Channel Extraction and Visualization

## Objective
To extract RGB channels, analyse their mean intensity, reconstruct the original image and compare green segmentation using RGB and HSV methods.

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Google Colab

## Practical Implementation
1. Image loading and BGR to RGB conversion.
2. RGB channel extraction and visualization.
3. Mean intensity analysis.
4. RGB intensity histograms.
5. Original image reconstruction.
6. RGB-based green segmentation.
7. HSV colour space conversion.
8. HSV-based green segmentation.
9. RGB and HSV segmentation comparison.
10. Threshold and lighting experiments.
11. Detected pixel analysis.

## Dataset
The practical uses five images:

- `01_cat.png`
- `02_grass.png` – Grayscale image, analysed separately.
- `03_chelsea.png`
- `04_vegetation.png`
- `05_greenbottle.png`

The four colour images are used for RGB channel extraction and RGB/HSV segmentation. The grayscale grass image is used for separate intensity analysis.

## How to Run
1. Open `P2_RGB_Channel_Extraction.ipynb` in Google Colab.
2. Upload the `P02_images.zip` dataset when prompted.
3. Run all notebook cells in sequence.

## Expected Results
- Original and individual RGB channel images.
- Mean intensity comparison.
- RGB histograms.
- Reconstructed images.
- RGB and HSV segmentation masks.
- Threshold and lighting experiment results.
- Comparison tables and observations.

## Conclusion
This practical demonstrates RGB channel extraction, image reconstruction and green colour segmentation using RGB and HSV colour spaces. It also explores how threshold values and lighting conditions affect segmentation results.
