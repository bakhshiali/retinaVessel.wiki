Welcome to the retinaVessel wiki!
# Retinal Vein Detection

## Project Overview
This project, *Retinal Vein Detection*, is an image-processing algorithm developed by Inventor **Ali Bakhshi (2020)** for extracting and visualizing blood vessels from retinal images. The algorithm enhances contrast, applies morphological operations, and uses contour detection to isolate and refine blood vessel structures.

## Objectives
- Automatically extract blood vessels from retinal images.
- Improve the contrast of retinal images using CLAHE (Contrast Limited Adaptive Histogram Equalization).
- Filter out noise and non-vessel structures.
- Provide a robust tool for ophthalmological analysis and medical imaging research.

## Methodology
### 1. **Image Preprocessing**
- **Input:** Retinal image (in BGR format).
- **Channel Separation:** Extract the green channel, as it provides the best vessel contrast.

```python
b, g, r = cv2.split(image)
```

- **Contrast Enhancement:** Apply CLAHE to the green channel.

```python
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
ceg = clahe.apply(g)
```

### 2. **Morphological Operations**
Sequential opening and closing operations with increasing kernel sizes to emphasize vessel-like structures and suppress noise.

```python
r1 = cv2.morphologyEx(ceg, cv2.MORPH_OPEN, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5,5)))
R1 = cv2.morphologyEx(r1, cv2.MORPH_CLOSE, cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5,5)))
```

### 3. **Noise Removal**
Binary thresholding and contour filtering are applied to remove small, irrelevant structures.

```python
ret, filter6 = cv2.threshold(filter5, 8, 255, cv2.THRESH_BINARY)
contours, _ = cv2.findContours(filter6.copy(), cv2.RETR_LIST, cv2.CHAIN_APPROX_SIMPLE)
```

### 4. **Shape Detection and Stain Removal**
Contours are classified as vessels or unwanted stains based on area and shape approximation.

```python
if len(approx) > 4 and 100 <= cv2.contourArea(cnt) <= 3000:
    shape = "stain"
else:
    shape = "veins"
```

### 5. **Final Vessel Extraction**
Invert the processed mask to obtain the final blood vessel map.

```python
bv = cv2.bitwise_not(finalImage)
```

## Output
The algorithm outputs:
1. **Original Image**: The input retinal image.
2. **Extracted Blood Vessels**: Binary image showing detected veins.

## Example Usage
```python
if __name__ == "__main__":
    path = "/path/to/images"
    file_name = "image.jpeg"
    imageIn = cv2.imread(f"{path}/{file_name}")
    bv = blood_vessel(imageIn)
```

## Dependencies
- Python 3.x
- OpenCV
- NumPy
- Matplotlib

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/retinal-vein-detection.git
   ```

2. Install dependencies:
   ```bash
   pip install numpy opencv-python matplotlib
   ```

## Future Improvements
- Integrating deep learning for improved vessel segmentation.
- Supporting multi-channel images for advanced medical analysis.
- Enhancing noise removal with advanced morphology techniques.

## Contribution
Contributions are welcome! Please open an issue or submit a pull request for improvements or bug fixes.

## License
This project is licensed under the MIT License.

