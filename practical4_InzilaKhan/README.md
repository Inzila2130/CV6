# Practical 4: Geometric Image Transformations

## Overview
This practical explores geometric transformations in digital image processing using Python and OpenCV. Rotation, translation, scaling, flipping, and interpolation techniques are applied to colour images to understand how they affect image orientation, position, dimensions, and quality.

## Objectives
- Perform image rotation at different angles.
- Apply horizontal and vertical translation.
- Resize images using different scaling factors.
- Perform horizontal and vertical flipping.
- Compare Nearest Neighbour, Bilinear, and Bicubic interpolation.
- Analyse image dimensions and interpolation quality.

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Google Colab

## Dataset
The practical uses three original colour images:
- `01_camera.png`
- `02_horse.png`
- `03_coffee.png`

The original dataset is provided in `P04_Geometric_Transformations.zip`.

## Transformations Performed

| Transformation | Values Used |
|---|---|
| Rotation | 30°, 45°, 90°, 180° |
| Horizontal Translation | 50 px, 100 px |
| Vertical Translation | 30 px, 60 px |
| Scaling | 0.5, 1.5, 2.0 |
| Flipping | Horizontal and Vertical |
| Interpolation | Nearest Neighbour, Bilinear, Bicubic |

## Repository Structure

```text
Practical-4/
│
├── practical4_InzilaKhan.ipynb
├── P04_Geometric_Transformations.zip
├── README.md
│
└── P4_Results/
    ├── Rotation/
    ├── Translation/
    ├── Scaling/
    ├── Flipping/
    ├── Interpolation/
    ├── dimension_comparison.csv
    └── interpolation_quality.csv
```

## Results and Analysis
The practical demonstrates how geometric transformations affect image properties:

- Rotation changes image orientation and may cause cropping.
- Translation changes the position of image content.
- Scaling changes image width and height.
- Flipping reverses the image along horizontal or vertical axes.
- Different interpolation methods produce different resizing results.

Nearest Neighbour may produce blocky results, Bilinear provides smoother results, and Bicubic generally produces smoother enlargement.

## Conclusion
Geometric transformations are important techniques in digital image processing and computer vision. This practical provided an understanding of how rotation, translation, scaling, flipping, and interpolation modify images and how these operations are useful in image preprocessing.
