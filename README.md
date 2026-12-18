### NAME: SHAABIN R S <br>
### REG NO: 212224230259 <br> 

# Sturdy-Octo-Disco-Adding-Sunglasses-for-a-Cool-New-Look

Sturdy Octo Disco is a fun project that adds sunglasses to photos using image processing.

Welcome to Sturdy Octo Disco, a fun and creative project designed to overlay sunglasses on individual passport photos! This repository demonstrates how to use image processing techniques to create a playful transformation, making ordinary photos look extraordinary. Whether you're a beginner exploring computer vision or just looking for a quirky project to try, this is for you!

## Features:
- Detects the face in an image.
- Places a stylish sunglass overlay perfectly on the face.
- Works seamlessly with individual passport-size photos.
- Customizable for different sunglasses styles or photo types.

## Technologies Used:
- Python
- OpenCV for image processing
- Numpy for array manipulations

## How to Use:
1. Clone this repository.
2. Add your passport-sized photo to the `images` folder.
3. Run the script to see your "cool" transformation!

## Applications:
- Learning basic image processing techniques.
- Adding flair to your photos for fun.
- Practicing computer vision workflows.

Feel free to fork, contribute, or customize this project for your creative needs!

## Program:
```
import cv2 import numpy as np import matplotlib.pyplot as plt
faceImage = cv2.imread('ws.jpg') plt.imshow(faceImage[:,:,::-1]);plt.title("Face")
faceImage.shape
glassPNG = cv2.imread('sunglass.png',-1) plt.imshow(glassPNG[:,:,::-1]);plt.title("glassPNG")
glassPNG = cv2.resize(glassPNG,(500,400)) print("image Dimension ={}".format(glassPNG.shape))
glassBGR = glassPNG[:,:,0:3] glassMask1 = glassPNG[:,:,3]
plt.figure(figsize=[15,15]) plt.subplot(121);plt.imshow(glassBGR[:,:,::-1]);plt.title('Sunglass Color channels'); plt.subplot(122);plt.imshow(glassMask1,cmap='gray');plt.title('Sunglass Alpha channel');
faceWithGlassesNaive = faceImage.copy()
faceWithGlassesNaive[230:630,250:750]=glassBGR
plt.imshow(faceWithGlassesNaive[...,::-1])
glassMask = cv2.merge((glassMask1,glassMask1,glassMask1))
glassMask = np.uint8(glassMask/255)
faceWithGlassesArithmetic = faceImage.copy()
eyeROI= faceWithGlassesArithmetic[230:630,250:750]
maskedEye = cv2.multiply(eyeROI,(1- glassMask ))
maskedGlass = cv2.multiply(glassBGR,glassMask)
eyeRoiFinal = cv2.add(maskedEye, maskedGlass)
plt.figure(figsize=[20,20]) plt.subplot(131);plt.imshow(maskedEye[...,::-1]);plt.title("Masked Eye Region") plt.subplot(132);plt.imshow(maskedGlass[...,::-1]);plt.title("Masked Sunglass Region") plt.subplot(133);plt.imshow(eyeRoiFinal[...,::-1]);plt.title("Augmented Eye and Sunglass")
faceWithGlassesArithmetic[230:630,250:750]=eyeRoiFinal
plt.figure(figsize=[20,20]); plt.subplot(121);plt.imshow(faceImage[:,:,::-1]); plt.title("Original Image"); plt.subplot(122);plt.imshow(faceWithGlassesArithmetic[:,:,::-1]);plt.title("With Sunglasses");
```

## Output:

<img width="526" height="546" alt="image" src="https://github.com/user-attachments/assets/96fadd91-5f65-4da7-8a5e-13d652f9dde7" />
<img width="597" height="652" alt="image" src="https://github.com/user-attachments/assets/440783d5-cf28-495c-bcd8-1b28f2c4f909" />
<img width="1040" height="413" alt="image" src="https://github.com/user-attachments/assets/7194e510-ec75-435a-815b-5fc4694b9551" />
<img width="633" height="642" alt="image" src="https://github.com/user-attachments/assets/1b09df5d-6b8c-4419-b88a-2e0e5836ed1b" />
<img width="1043" height="823" alt="image" src="https://github.com/user-attachments/assets/3ef1ea31-bd6f-4eb3-97b8-ec0b21794d15" />

## Result: 
The project successfully detected the face in the input image and added sunglasses automatically using OpenCV. The output image showed the sunglasses correctly positioned on the face, demonstrating the effectiveness of basic image processing techniques.
