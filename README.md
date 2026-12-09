# CANNY-EDGE-DETECTION

## Name : Subhash V
## Reg No : 212224240163

# AIM
To implement Canny Edge Detection using Python and OpenCV to identify and highlight the edges present in an input image.

# OBJECTIVES 

1. To load an input image using OpenCV.

2. To convert the image into grayscale format.

3. To apply Gaussian Blur for noise reduction.

4. To detect edges using the Canny Edge Detection technique.

5. To display the original image and detected edges using Matplotlib.

# PROCEDURE

1. Import the required libraries such as OpenCV and Matplotlib.

2. Load the input image in grayscale using cv2.imread().

3. Apply Gaussian Blur using cv2.GaussianBlur() with a 5×5 kernel to reduce noise.

4. Apply Canny Edge Detection using cv2.Canny() with threshold values 50 and 150.

5. Store the detected edges in an output variable.

6. Display the original grayscale image and detected edge image using Matplotlib.

7. Compare both images to observe the detected edges.

# PROGRAM

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread(r"E:\College\THIRD YEAR\5TH SEM\DIPT\chandru1.jpeg",cv2.IMREAD_GRAYSCALE)

blurred =cv2.GaussianBlur(img, (5,5),0)

edges = cv2.Canny(blurred, 50, 150) 

plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()

```

# OUTPUT

<img width="627" height="426" alt="download" src="https://github.com/user-attachments/assets/9e9d9dd1-7059-4ea7-87ec-3ac1255283db" />


# RESULT

Thus, Canny Edge Detection was successfully implemented using Python and OpenCV. The edges present in the input image were detected and displayed clearly using the Canny Edge Detection technique.





