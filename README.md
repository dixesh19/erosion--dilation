# Implementation-of-Erosion-and-Dilation

## NAME : DINESH R
## REG NO :212224240037
## Aim
To implement Erosion and Dilation using Python and OpenCV.
## Software Required
1. Anaconda - Python 3.7
2. OpenCV
## Algorithm:
### Step 1:
Import necessary libraries, including OpenCV (cv2) and Matplotlib (plt), to load, manipulate, and display images.

### Step 2:
Use cv2.putText() to add text to the image at a specific location with chosen font, size, color, and thickness.

### Step 3:
Define a structuring element using cv2.getStructuringElement() to specify the shape and size for morphological transformations.

### Step 4:
Apply erosion to the image using cv2.erode() with the structuring element to shrink white regions and reduce noise.

### Step 5:
Dilate the eroded image using cv2.dilate() with the structuring element to expand white regions and enhance features.

### Step 6:
Display the original and processed images using plt.imshow() with proper axis configuration and titles for comparison.

### Step 7:
Finalize by calling plt.show() to display all images in a single figure for easy visualization and comparison.
 
## Program:


# Import the necessary packages
```
import cv2
import numpy as np
import matplotlib.pyplot as plt
```
# Create a blank image 
```
image = np.zeros((500, 500, 3), dtype=np.uint8)
```

# Create the Text using cv2.putText
```
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'Hello World', (100, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
```


# Create the structuring element
```
print(" DINESH R")
print("212224240037")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('off')

```
# Create a simple square kernel
```
kernel = np.ones((3, 3), np.uint8)
```

# Applying Erosion (Shrinking effect)
```
eroded_image = cv2.erode(image, kernel, iterations=1)

```

# Erode the image
```
print(" DINESH R")
print("212224240037")
plt.imshow(cv2.cvtColor(eroded_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Eroded Image")
plt.axis('off')

```
# Applying Dilation (Expanding effect)
```
dilated_image = cv2.dilate(image, kernel, iterations=1)
```

# Dilate the image
```
print(" DINESH R")
print("212224240037")

plt.imshow(cv2.cvtColor(dilated_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Dilated Image")
plt.axis('off')

```
## Output:

### Display the input Image

<img width="892" height="620" alt="image" src="https://github.com/user-attachments/assets/776a4c17-b9fe-4fb8-9c58-88c59ea53d61" />


### Display the Eroded Image

<img width="832" height="632" alt="image" src="https://github.com/user-attachments/assets/1553c7fb-50dc-40d7-917c-4dd16f139622" />


### Display the Dilated Image

<img width="918" height="626" alt="image" src="https://github.com/user-attachments/assets/fbb5b47e-bee7-40e0-bde1-953b07a5326e" />


## Result
Thus the generated text image is eroded and dilated using python and OpenCV.
