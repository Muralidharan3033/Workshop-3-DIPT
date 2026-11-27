# WORKSHOP 3-Canny Edge Detection

**Name:** MURALIDHARAN M

**Register Number:** 212223040120

## Aim

To implement the Canny Edge Detection algorithm using Python and OpenCV on a sample grayscale image to identify and extract the edges and boundaries of objects.

## Introduction

Canny Edge Detection is a popular image processing technique used to identify the edges and boundaries of objects in an image. It was developed by John F. Canny.

The algorithm detects sudden changes in image intensity and converts them into thin edges. It helps in identifying important features such as object boundaries, facial features, and shapes.

Canny Edge Detection is widely used in computer vision applications such as object detection, face recognition, image segmentation, and feature extraction.

## Algorithm

The Canny Edge Detection algorithm consists of the following five steps:

1. **Noise Reduction:** Apply Gaussian Blur to the input image to remove unwanted noise.
2. **Gradient Calculation:** Calculate the intensity gradients in horizontal and vertical directions using Sobel operators.
3. **Non-Maximum Suppression:** Remove unwanted pixels to obtain thin and sharp edges.
4. **Double Thresholding:** Classify pixels into strong edges, weak edges, and non-edges based on threshold values.
5. **Edge Tracking by Hysteresis:** Connect weak edges to strong edges and remove unnecessary weak edges.

## Program

```python
import cv2
import matplotlib.pyplot as plt

# Read the input image in grayscale
img = cv2.imread('Murali.jpeg', cv2.IMREAD_GRAYSCALE)

# Apply Gaussian Blur to remove noise
blurred = cv2.GaussianBlur(img, (5, 5), 0)

# Apply Canny Edge Detection
edges = cv2.Canny(blurred, 50, 150)

# Display original image and detected edges
plt.figure(figsize=(10, 5))

plt.subplot(121)
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(122)
plt.imshow(edges, cmap='gray')
plt.title('Detected Edges')
plt.axis('off')

plt.show()
```

## Output

<img width="742" height="426" alt="image" src="https://github.com/user-attachments/assets/afa7cf84-a6ab-4535-8646-c66399b1d861" />


## Effect of Different Parameter Settings

Different parameter settings produce different edge detection results.

### Case 1: Lower Threshold (50, 100)

- Detects more edges and small details.
- Identifies weak edges in the image.
- May also detect unwanted noise.

### Case 2: Medium Threshold (50, 150)

- Produces a balanced edge detection result.
- Clearly identifies important facial features and object boundaries.
- Preserves important details while reducing unwanted edges.

### Case 3: Higher Threshold (150, 250)

- Detects fewer edges.
- Retains only stronger boundaries.
- Some small details and weaker edges may disappear.

### Effect of Gaussian Blur

- A smaller Gaussian kernel preserves more image details but may retain noise.
- A larger Gaussian kernel removes more noise but may eliminate small edges.
- A (5, 5) kernel provides a balance between noise reduction and detail preservation.

Therefore, selecting suitable threshold values and Gaussian kernel sizes is important for obtaining accurate edge detection results.

## Discussion of Detected Edges

The Canny Edge Detection algorithm was successfully applied to a grayscale portrait image.

The following edges were detected in the output:

1. **Hair:** The outer boundary and some internal details of the hair were identified.
2. **Eyes and Eyebrows:** The edges around the eyes and eyebrows were clearly detected.
3. **Nose and Lips:** The boundaries of the nose and lips were identified.
4. **Face:** The outer facial boundary, ears, and jawline were detected.
5. **Shirt:** The checkered pattern and boundaries of the shirt were clearly visible.
6. **Background:** Most of the background remained black because it contained fewer significant intensity changes.

The detected edges appear as thin white lines on a black background. The algorithm successfully extracted the important features and boundaries from the original image.


## Result

Thus, the Canny Edge Detection algorithm was successfully implemented using Python and OpenCV. The edges and boundaries of the sample image were detected effectively. The experiment also demonstrated how different threshold values and Gaussian Blur settings influence the edge detection results.

