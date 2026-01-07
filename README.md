# Project: Image Processing

## Description
This project applies basic **image processing techniques to a single image** using **Python** and **OpenCV**.  
The main focus is to demonstrate fundamental preprocessing operations commonly used in computer vision.

A detailed explanation of theory, methodology, and results is provided in the **separate project report** submitted for academic evaluation.


## Technologies Used
- Python  
- OpenCV (cv2)  
- Matplotlib  


## Input
- Single image  
- Example path (Kaggle):

---

## Features
- BGR to RGB conversion  
- Grayscale conversion  
- Image resizing  
- Gaussian blur  
- Binary thresholding  
- Canny edge detection  

---

## Code
```python
import cv2
import matplotlib.pyplot as plt
import os

image_path = "/kaggle/input/ak-image/gun2.jpg"
image = cv2.imread(image_path)

rgb_image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
gray_image = cv2.cvtColor(rgb_image, cv2.COLOR_RGB2GRAY)
resized_image = cv2.resize(gray_image, (300, 300))
blurred_image = cv2.GaussianBlur(resized_image, (5, 5), 0)
_, threshold_image = cv2.threshold(blurred_image, 127, 255, cv2.THRESH_BINARY)
edges = cv2.Canny(blurred_image, 50, 150)
