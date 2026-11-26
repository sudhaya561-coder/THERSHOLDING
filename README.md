# EXP 8 :THERSHOLDING

# NAME : UDHAYA S
# REG NO: 212225230287
# DATE : 26-11-2026

## **Aim**

To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using Python and OpenCV.

## **Software Required**

1. Anaconda – Python 3.7
2. OpenCV

## **Algorithm**

### **Step 1:**

Import the required libraries such as OpenCV (`cv2`), NumPy and Matplotlib.

### **Step 2:**

Read the input image using `cv2.imread()` and convert it into a grayscale image.

### **Step 3:**

Apply global thresholding using `cv2.threshold()` to segment the image based on a fixed threshold value.

### **Step 4:**

Apply adaptive thresholding and Otsu's thresholding using `cv2.adaptiveThreshold()` and `cv2.THRESH_OTSU`.

### **Step 5:**

Display the original image and all segmented output images using Matplotlib.

# PROGRAM :
~~~ PYTHON
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 2: Read the image and convert to grayscale
image = cv2.imread('udhaya.jpeg')  # Replace with your image file path
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)  # Convert to grayscal

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert from BGR to RGB for display
plt.title("Original Image")
plt.axis('off')

# Step 3: Use Global Thresholding to segment the image
# Apply global thresholding with a threshold value of 127
_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)

# Step 4: Use Adaptive Thresholding to segment the image
# Apply adaptive thresholding using Gaussian method
adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)

# Step 5: Use Otsu's method to segment the image
# Apply Otsu's method for optimal thresholding
_, otsu_thresholded = cv2.threshold(gray_image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)


# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')
# Show the plot
plt.tight_layout()
plt.show()

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Otsu's Method
plt.subplot(2, 2, 4)# Show the plot
plt.tight_layout()
plt.title("Otsu's Method")
plt.imshow(otsu_thresholded, cmap='gray')
~~~
# OUTPUT :

<img width="151" height="243" alt="image" src="https://github.com/user-attachments/assets/3e31499c-1372-4d27-b005-5f5618d6d896" /><br>

<img width="216" height="287" alt="image" src="https://github.com/user-attachments/assets/2478f1f0-4db9-4b82-aa2d-64ef91b067fb" /><br>

<img width="225" height="242" alt="image" src="https://github.com/user-attachments/assets/06b8e662-e64b-4a45-b58e-25497167467c" /><br>

<img width="238" height="292" alt="image" src="https://github.com/user-attachments/assets/25725422-0752-4e11-ad26-43b29114a8f0" /><br>


## **Result**

Thus, image segmentation using Global Thresholding, Adaptive Thresholding and Otsu's Thresholding was performed successfully using Python and OpenCV.
