# Practical 3: Image Negative and Binary Thresholding

## Objective
To implement image negative and binary thresholding techniques using Python and OpenCV, compare different thresholding methods, and analyse their effectiveness in document image processing.

## Theory
Image negative reverses pixel intensity values, converting dark regions into bright regions and vice versa.

Binary thresholding converts a grayscale image into a black-and-white image by comparing each pixel intensity with a predefined threshold value.

These techniques are widely used in document processing, image segmentation and Optical Character Recognition (OCR).

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Google Colab

## Dataset
Three document images were used:
- Original document image
- Low-contrast faded document
- Document with uneven illumination

## Practical Implementation
1. Loading document images and converting them to grayscale.
2. Generating image negatives.
3. Applying fixed binary thresholding using threshold values 80, 127, 180 and 200.
4. Implementing Otsu's automatic thresholding.
5. Implementing adaptive thresholding.
6. Calculating black and white pixel percentages.
7. Comparing the results of different thresholding methods.
8. Analysing text visibility and foreground-background separation.

## Thresholding Methods

| Method | Description |
|---|---|
| Fixed Thresholding | Uses predefined threshold values to convert grayscale images into binary images. |
| Otsu's Thresholding | Automatically selects a global threshold based on the image histogram. |
| Adaptive Thresholding | Calculates local threshold values to handle uneven illumination. |

## Results and Observations
- Image negative reverses the intensity values of the original grayscale images.
- Different fixed threshold values produce different segmentation results.
- Otsu's method automatically determines a threshold for each image.
- Adaptive thresholding is useful for documents with uneven illumination.
- Black and white pixel percentages help compare the segmentation results.
- Visual comparison helps identify the method that provides clearer text-background separation.

## Conclusion
Image negative, fixed thresholding, Otsu's thresholding and adaptive thresholding were successfully implemented using OpenCV.

The experiment demonstrated that different thresholding methods produce different results depending on image characteristics. Adaptive thresholding is particularly useful for documents with uneven illumination, while Otsu's method provides automatic global threshold selection.

These techniques are useful in document image processing and help prepare images for further OCR applications.

## Repository Structure

```text
Practical3_InzilaKhan/
│
├── practical3_InzilaKhan.ipynb
├── P03_Thresholding_Documents/
│   ├── 01_page_original.png
│   ├── 02_page_low_contrast_faded.png
│   └── 03_page_uneven_illumination.png
│
├── P3_Results/
│
└── README.md
```

## How to Run
1. Open the notebook using Google Colab.
2. Upload or extract the dataset into the required directory.
3. Run the notebook cells sequentially.
4. View the generated image negative and thresholding results.
5. Analyse the comparison table and observations.