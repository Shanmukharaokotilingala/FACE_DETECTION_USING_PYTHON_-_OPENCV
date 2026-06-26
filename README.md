# Face Detection Mini Project

This project detects faces in an image or from your webcam using OpenCV.

## Setup

1. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the script on an image:
   ```bash
   python face_detection.py --image sample_image.ppm
   ```

3. Run webcam mode:
   ```bash
   python face_detection.py --camera
   ```

The output image will be saved next to the source file with `_detected` added to its name.
