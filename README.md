# Face and Eye Detection Using OpenCV

## Overview
This repository implements automated face and eye detection in static images and live video streams using OpenCV's pre-trained Haar feature-based cascade classifiers. It demonstrates the application of cascade classifiers, evaluates detection performance under varying conditions such as single portraits, multi-person scenes, and subjects with eyewear, and explores parameter tuning for scale factors and neighbor thresholds. Additionally, it provides an implementation for real-time face tracking through webcam capture.

## Prerequisites
To run this project, Python 3.8 or higher is required along with the necessary scientific and computer vision packages.

### Dependencies
Install the required libraries using pip:

```bash
pip install opencv-python numpy matplotlib notebook
```

### Pre-trained Models
No external model downloads are necessary. The project utilizes OpenCV's built-in Haar cascade XML files (`haarcascade_frontalface_default.xml` and `haarcascade_eye.xml`), which are included by default with `opencv-python` and accessible via `cv2.data.haarcascades`.

## How to Run

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/Face-Eye-Detection-OpenCV.git
   cd Face-Eye-Detection-OpenCV
   ```

2. **Set Up a Virtual Environment (Recommended)**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux / macOS
   source venv/bin/activate
   ```

3. **Install Required Packages**
   ```bash
   pip install opencv-python numpy matplotlib notebook
   ```

4. **Launch the Notebook**
   ```bash
   jupyter notebook Face-Eye-Detection-OpenCV.ipynb
   ```

5. **Run the Analysis Pipeline**
   - **Image Ingestion:** Load sample images (`Ryan.jpg`, `Chandler.png`, and `PaulWalker.jpg`) with `cv2.imread` and convert BGR color channels to RGB for Matplotlib rendering.
   - **Frontal Face Detection:** Run the `detect_face()` function using `haarcascade_frontalface_default.xml` configured with `scaleFactor=1.1` and `minNeighbors=5`.
   - **Parameter Tuning:** Execute `adj_detect_face()` with `scaleFactor=1.2` to observe the detector's sensitivity on group photographs with angled or profile faces.
   - **Eye Detection:** Execute `detect_eyes()` using `haarcascade_eye.xml` on portrait images to assess performance on unobstructed eyes versus subjects wearing glasses.
   - **Real-Time Video Detection:** Initialize camera capture using `cv2.VideoCapture` to stream frames, apply detection in real time, and display annotated frames with live figure updates. *(Note: Adjust the camera index in `cv2.VideoCapture(1)` to `0` if using a default built-in webcam).*

## Results
- **Face Detection:** Detected faces are demarcated with white rectangular bounding boxes (`cv2.rectangle` with line thickness 10). Frontal faces in unobstructed portraits (such as `Chandler.png`) are reliably identified. In multi-subject images (`PaulWalker.jpg`), frontal faces are accurately localized, whereas profile or partially turned faces may be bypassed due to the geometric orientation constraints of frontal cascades.
- **Eye Detection:** The eye detector performs accurately on unobstructed frontal portraits (`Ryan.jpg`). However, for subjects wearing eyeglasses (`Chandler.png`), reflections and frame borders alter the characteristic intensity gradients around the iris and sclera, preventing positive detection under standard threshold parameters.
- **Real-Time Video:** Camera frames are processed on a per-frame basis, providing responsive bounding box tracking around the subject's face during live streaming.

## References
- Viola, P., & Jones, M. (2001). *Rapid Object Detection using a Boosted Cascade of Simple Features*. IEEE Computer Society Conference on Computer Vision and Pattern Recognition (CVPR).
- OpenCV Documentation: [Cascade Classifier Tutorial](https://docs.opencv.org/master/db/d28/tutorial_cascade_classifier.html)
- OpenCV Source: [Haar Cascades Repository](https://github.com/opencv/opencv/tree/master/data/haarcascades)
