# Face and Eye Detection Using OpenCV

This notebook demonstrates face and eye detection in sample images and live webcam frames using OpenCV's pre-trained Haar cascade classifiers. It also explores how detector parameters and image conditions affect the results.

## Features

- Detect frontal faces and eyes in the supplied sample images.
- Compare detection behavior with different `scaleFactor` and `minNeighbors` settings.
- Access OpenCV's bundled Haar cascade files through `cv2.data.haarcascades`; no separate model download is needed.
- Optionally run face detection on a live webcam stream.

## Requirements

Python 3.8 or newer is recommended. Create a virtual environment and install the packages:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
python -m pip install opencv-python numpy matplotlib notebook
```

## Run

Clone the repository and launch the notebook from its root directory:

```bash
git clone https://github.com/bsuryaprakash06/Face-Eye-Detection-OpenCV.git
cd Face-Eye-Detection-OpenCV
jupyter notebook Face-Eye-Detection-OpenCV.ipynb
```

Run the cells in order. The notebook uses the supplied `Ryan.jpg`, `Chandler.PNG`, and `PaulWalker.jpg` images. File-name capitalization matters on case-sensitive systems.

The webcam portion requires a connected camera and may need a different device index. If the default camera does not open, change the index passed to `cv2.VideoCapture` (for example, from `1` to `0`). Stop the notebook cell when finished to release the camera.

## Repository contents

```text
.
├── Chandler.PNG
├── Face-Eye-Detection-OpenCV.ipynb
├── PaulWalker.jpg
├── Ryan.jpg
├── LICENSE
└── README.md
```

## Limitations

Haar cascades work best on clear, front-facing subjects. Profile faces, occlusion, poor lighting, and glasses can reduce detection accuracy. This educational example is not a biometric identification system.

## References

- Viola, P., and Jones, M. (2001). Rapid Object Detection using a Boosted Cascade of Simple Features. *CVPR*.
- [OpenCV Cascade Classifier tutorial](https://docs.opencv.org/4.x/db/d28/tutorial_cascade_classifier.html)
- [OpenCV Haar cascade data](https://github.com/opencv/opencv/tree/4.x/data/haarcascades)

## License

See [LICENSE](LICENSE) for the terms applicable to this repository.
