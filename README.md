# CampusEye README

CampusEye is a Google Colab-based computer vision project for campus human analysis.  
The system performs:

1. Person detection using MediaPipe Object Detector / EfficientDet-Lite  
2. Human pose estimation using MediaPipe Pose  
3. Face recognition using `face_recognition` embeddings  
4. Integrated processing on images and video frames  

This README explains how to set up the Colab environment, where to upload images, and how to run the notebook.

# 1. Google Drive Folder Structure

Create the following folder structure inside your Google Drive:
MyDrive/
└── CampusEye/
    ├── raw/
    │   ├── detection_raw/
    │   │   ├── single_clear/
    │   │   ├── multiple_people/
    │   │   ├── occluded/
    │   │   └── challenging/
    │   │
    │   ├── posture_raw/
    │   │   ├── standing/
    │   │   ├── sitting/
    │   │   └── raising_hand/
    │   │
    │   ├── known_faces_raw/
    │   │   ├── Person1/
    │   │   ├── Person2/
    │   │   └── Person3/
    │   │
    │   └── face_test_raw/
    │       ├── known_single/
    │       ├── known_multiple/
    │       └── strangers/
    │
    ├── images/
    │   ├── single_clear/
    │   ├── multiple_people/
    │   ├── occluded/
    │   └── challenging/
    │
    ├── posture_images/
    │   ├── standing/
    │   ├── sitting/
    │   └── raising_hand/
    │
    ├── known_faces/
    │   ├── Person1/
    │   ├── Person2/
    │   └── Person3/
    │
    ├── face_test_images/
    │   ├── known_single/
    │   ├── known_multiple/
    │   └── strangers/
    │
    ├── video/
    │   └── campus_video.mp4
    │
    ├── outputs/
    │   ├── detection_results/
    │   ├── pose_results/
    │   ├── face_results/
    │   └── video_frames/
    │
    ├── labels/
    │   ├── detection_labels.csv
    │   ├── posture_labels.csv
    │   └── face_test_labels.csv
    │
    └── diagrams/
        └── pipeline_diagram.png

        The raw/ folder is for original images.

The other folders are for resized images used by the notebook.

2. Dataset Requirements
2.1 Person Detection Images
Upload 30 original images into:

CampusEye/raw/detection_raw/

Use this distribution:
raw/detection_raw/single_clear/       → 10 images
raw/detection_raw/multiple_people/    → 10 images
raw/detection_raw/occluded/           → 5 images
raw/detection_raw/challenging/        → 5 images

After resizing, the notebook saves them to:
CampusEye/images/

All detection images should be resized to:
640 × 480

2.2 Posture Images
Upload 15 posture images into:
CampusEye/raw/posture_raw/

Use this distribution:
raw/posture_raw/standing/        → 5 images
raw/posture_raw/sitting/         → 5 images
raw/posture_raw/raising_hand/    → 5 images

After resizing, the notebook saves them to:
CampusEye/posture_images/

2.3 Known Face Database
Upload 3–5 known people into:
CampusEye/raw/known_faces_raw/

Each person must have their own folder.
Example:
raw/known_faces_raw/
├── Ali/
│   ├── Ali_01.jpg
│   ├── Ali_02.jpg
│   └── Ali_03.jpg
│
├── Sara/
│   ├── Sara_01.jpg
│   ├── Sara_02.jpg
│   └── Sara_03.jpg
│
└── Ahmed/
    ├── Ahmed_01.jpg
    ├── Ahmed_02.jpg
    └── Ahmed_03.jpg

Each person should have 3–5 clear face images.

After resizing, the notebook saves them to:
CampusEye/known_faces/
2.4 Face Recognition Test Images
Upload 20 test images into:
CampusEye/raw/face_test_raw/

Use this distribution:
raw/face_test_raw/known_single/      → 8 images
raw/face_test_raw/known_multiple/    → 6 images
raw/face_test_raw/strangers/         → 6 images

After resizing, the notebook saves them to:
CampusEye/face_test_images/

2.5 Video File
Upload one short video into:
CampusEye/video/

Recommended video:
20–30 seconds
1–2 people
MP4 format
Rename it as:
campus_video.mp4

Final path:
CampusEye/video/campus_video.mp4

3. Recommended Image Format
Use:
.jpg
.jpeg
.png
Avoid:
.heic
.webp
If you use an iPhone, change camera settings to save JPG:
Settings → Camera → Formats → Most Compatible

4. Colab Environment Setup
Open the project notebook in Google Colab.
At the start of the notebook, install the required libraries:
!pip install -q mediapipe opencv-python matplotlib pandas scikit-learn seaborn
!pip install -q face_recognition
!pip install -q python-docx
Then mount Google Drive:
from google.colab import drive
drive.mount('/content/drive')
Set base paths:
BASE_DIR = "/content/drive/MyDrive/CampusEye"

IMAGE_DIR = f"{BASE_DIR}/images"
POSTURE_DIR = f"{BASE_DIR}/posture_images"
KNOWN_DIR = f"{BASE_DIR}/known_faces"
FACE_TEST_DIR = f"{BASE_DIR}/face_test_images"
VIDEO_PATH = f"{BASE_DIR}/video/campus_video.mp4"
OUTPUT_DIR = f"{BASE_DIR}/outputs"
5. Create Folder Structure Automatically
If the folders do not exist, run this cell:
import os

BASE_DIR = "/content/drive/MyDrive/CampusEye"

folders = [
    "raw/detection_raw/single_clear",
    "raw/detection_raw/multiple_people",
    "raw/detection_raw/occluded",
    "raw/detection_raw/challenging",

    "raw/posture_raw/standing",
    "raw/posture_raw/sitting",
    "raw/posture_raw/raising_hand",

    "raw/known_faces_raw",
    "raw/face_test_raw/known_single",
    "raw/face_test_raw/known_multiple",
    "raw/face_test_raw/strangers",

    "images/single_clear",
    "images/multiple_people",
    "images/occluded",
    "images/challenging",

    "posture_images/standing",
    "posture_images/sitting",
    "posture_images/raising_hand",

    "known_faces",
    "face_test_images/known_single",
    "face_test_images/known_multiple",
    "face_test_images/strangers",

    "video",
    "outputs/detection_results",
    "outputs/pose_results",
    "outputs/face_results",
    "outputs/video_frames",

    "labels",
    "diagrams"
]

for folder in folders:
    os.makedirs(os.path.join(BASE_DIR, folder), exist_ok=True)

print("CampusEye folder structure created.")


6. Resizing Images
The assignment requires detection images to be resized to:
640 × 480

Use this resizing function to keep aspect ratio and add padding:
import cv2
import numpy as np
import os

def resize_with_padding(input_path, output_path, target_size=(640, 480), color=(0, 0, 0)):
    img = cv2.imread(input_path)

    if img is None:
        print("Could not read:", input_path)
        return

    target_w, target_h = target_size
    h, w = img.shape[:2]

    scale = min(target_w / w, target_h / h)

    new_w = int(w * scale)
    new_h = int(h * scale)

    resized = cv2.resize(img, (new_w, new_h))

    canvas = np.full((target_h, target_w, 3), color, dtype=np.uint8)

    x_offset = (target_w - new_w) // 2
    y_offset = (target_h - new_h) // 2

    canvas[y_offset:y_offset + new_h, x_offset:x_offset + new_w] = resized

    os.makedirs(os.path.dirname(output_path), exist_ok=True)
    cv2.imwrite(output_path, canvas)


Bulk resize function:
def bulk_resize_folder(input_folder, output_folder, prefix, size=(640, 480)):
    os.makedirs(output_folder, exist_ok=True)

    valid_ext = (".jpg", ".jpeg", ".png")

    files = sorted([
        f for f in os.listdir(input_folder)
        if f.lower().endswith(valid_ext)
    ])

    for i, filename in enumerate(files, start=1):
        input_path = os.path.join(input_folder, filename)
        output_filename = f"{prefix}_{i:02d}.jpg"
        output_path = os.path.join(output_folder, output_filename)

        resize_with_padding(input_path, output_path, target_size=size)

    print(f"Resized {len(files)} images from {input_folder}")
    print(f"Saved to {output_folder}")


Resize detection images:
bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/detection_raw/single_clear",
    output_folder=f"{BASE_DIR}/images/single_clear",
    prefix="single_clear"
)

bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/detection_raw/multiple_people",
    output_folder=f"{BASE_DIR}/images/multiple_people",
    prefix="multiple_people"
)

bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/detection_raw/occluded",
    output_folder=f"{BASE_DIR}/images/occluded",
    prefix="occluded"
)

bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/detection_raw/challenging",
    output_folder=f"{BASE_DIR}/images/challenging",
    prefix="challenging"
)


Resize posture images:
bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/posture_raw/standing",
    output_folder=f"{BASE_DIR}/posture_images/standing",
    prefix="standing"
)

bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/posture_raw/sitting",
    output_folder=f"{BASE_DIR}/posture_images/sitting",
    prefix="sitting"
)

bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/posture_raw/raising_hand",
    output_folder=f"{BASE_DIR}/posture_images/raising_hand",
    prefix="raising_hand"
)


Resize face test images:
bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/face_test_raw/known_single",
    output_folder=f"{BASE_DIR}/face_test_images/known_single",
    prefix="known_single"
)

bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/face_test_raw/known_multiple",
    output_folder=f"{BASE_DIR}/face_test_images/known_multiple",
    prefix="known_multiple"
)

bulk_resize_folder(
    input_folder=f"{BASE_DIR}/raw/face_test_raw/strangers",
    output_folder=f"{BASE_DIR}/face_test_images/strangers",
    prefix="stranger"
)


7. Resize Known Face Database
Known faces have person-specific folders, so use this function:
def resize_known_faces(raw_known_dir, output_known_dir):
    valid_ext = (".jpg", ".jpeg", ".png")

    for person_name in os.listdir(raw_known_dir):
        raw_person_folder = os.path.join(raw_known_dir, person_name)

        if not os.path.isdir(raw_person_folder):
            continue

        output_person_folder = os.path.join(output_known_dir, person_name)
        os.makedirs(output_person_folder, exist_ok=True)

        files = sorted([
            f for f in os.listdir(raw_person_folder)
            if f.lower().endswith(valid_ext)
        ])

        for i, filename in enumerate(files, start=1):
            input_path = os.path.join(raw_person_folder, filename)
            output_path = os.path.join(output_person_folder, f"{person_name}_{i:02d}.jpg")

            resize_with_padding(input_path, output_path, target_size=(640, 480))

        print(f"{person_name}: resized {len(files)} images")


Run:
resize_known_faces(
    raw_known_dir=f"{BASE_DIR}/raw/known_faces_raw",
    output_known_dir=f"{BASE_DIR}/known_faces"
)


8. Verify Images Are Loaded Correctly
Use recursive image loading because the images are inside subfolders.
def collect_image_paths(root_folder):
    valid_ext = (".jpg", ".jpeg", ".png")
    image_paths = []

    for current_root, dirs, files in os.walk(root_folder):
        for file in files:
            if file.lower().endswith(valid_ext):
                image_paths.append(os.path.join(current_root, file))

    return sorted(image_paths)

Check dataset sizes:
detection_image_paths = collect_image_paths(f"{BASE_DIR}/images")
posture_image_paths = collect_image_paths(f"{BASE_DIR}/posture_images")
face_test_paths = collect_image_paths(f"{BASE_DIR}/face_test_images")

print("Detection images:", len(detection_image_paths))
print("Posture images:", len(posture_image_paths))
print("Face test images:", len(face_test_paths))


Expected output:
Detection images: 30
Posture images: 15
Face test images: 20

9. Display Image Grid
import cv2
import matplotlib.pyplot as plt
import os

def show_image_grid(paths, rows=5, cols=6, figsize=(18, 12), titles=True):
    plt.figure(figsize=figsize)

    for i, path in enumerate(paths[:rows * cols]):
        img = cv2.imread(path)

        if img is None:
            print("Could not read:", path)
            continue

        img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

        plt.subplot(rows, cols, i + 1)
        plt.imshow(img)

        if titles:
            plt.title(os.path.basename(path), fontsize=8)

        plt.axis("off")

    plt.tight_layout()
    plt.show()


For detection dataset:
show_image_grid(detection_image_paths, rows=5, cols=6)


For posture dataset:
show_image_grid(posture_image_paths, rows=3, cols=5)


For face test dataset:
show_image_grid(face_test_paths, rows=4, cols=5)


10. How to Run the Notebook
Run the notebook in this order:

Step 1: Setup
Run cells for:
library installation
Google Drive mounting
path definitions
folder creation

Step 2: Upload Data
Upload images and video into the correct raw/ folders in Google Drive.

Step 3: Resize Data
Run resizing cells to generate final datasets:

raw/detection_raw/      → images/
raw/posture_raw/        → posture_images/
raw/known_faces_raw/    → known_faces/
raw/face_test_raw/      → face_test_images/

Step 4: Verify Data
collect_image_paths()
show_image_grid()

Confirm that:
30 detection images appear
15 posture images appear
20 face test images appear

Step 5: Part 1 Markdown
Complete the written problem analysis, system design, pipeline diagram, model selection table, and failure predictions.

Step 6: Part 2 Person Detection
MediaPipe Object Detector setup
person detection on 30 images
annotated result grid
manual TP/FP/FN evaluation
threshold experiments: 0.2, 0.4, 0.7
inference time measurement
bar chart

Step 7: Part 3 Pose Estimation
MediaPipe Pose on 30 detection images
skeleton visualisation
landmark coordinate printing
coordinate-based posture classifier
angle-based posture classifier
accuracy comparison

Step 8: Part 4 Face Recognition
known face database loading
face encoding extraction
face recognition on 20 test images
manual TP/FP/FN/TN evaluation
tolerance experiments: 0.4, 0.6, 0.8
distance histogram
t-SNE plot

Step 9: Part 5 Integration
video loading
process every 5th frame
run detection + pose + face recognition
save annotated frames
measure average processing time per frame

Step 10: Reflection and Report
Critical Analysis
Revisit predictions
Failure comparison
Ethics discussion
CEP trade-off discussion
References

11. Output Files
The notebook saves outputs to:
CampusEye/outputs/

Recommended output structure:
outputs/
├── detection_results/
│   ├── best_detection.jpg
│   └── worst_detection.jpg
│
├── pose_results/
│   ├── best_pose.jpg
│   └── worst_pose.jpg
│
├── face_results/
│   ├── best_face.jpg
│   ├── worst_face.jpg
│   ├── distance_histogram.png
│   └── tsne_plot.png
│
└── video_frames/
    ├── frame_00000.jpg
    ├── frame_00005.jpg
    └── ...

12. Common Problems and Fixes
Problem: 0 images found
Reason: images are inside subfolders but your code only checks the main folder.

Fix: use recursive loading:
image_paths = collect_image_paths(f"{BASE_DIR}/images")

Problem: cv2.imread() returns None
Possible reasons:

Wrong file path
Unsupported file type
File is corrupted
File extension is .HEIC or .webp
Fix:

Use .jpg, .jpeg, or .png.

Problem: Google Drive path not found
Check:
import os

print(os.path.exists("/content/drive/MyDrive/CampusEye"))


If output is:
False

then your folder name or path is wrong.

Problem: Face recognition install fails
If face_recognition fails to install, restart runtime and run:
!pip install -q cmake
!pip install -q dlib
!pip install -q face_recognition


Then restart runtime again and run the notebook from the beginning.

Problem: MediaPipe import error
Restart the Colab runtime:
Runtime → Restart runtime

Then reinstall:
!pip install -q mediapipe


13. Required Libraries
The project uses:
mediapipe
opencv-python
matplotlib
numpy
pandas
scikit-learn
seaborn
face_recognition
python-docx

Main imports:
import os
import cv2
import time
import math
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import mediapipe as mp
import face_recognition
from sklearn.manifold import TSNE


14. Notes for Final Submission
Part 1 written analysis
Pipeline diagram
Model selection table
Failure predictions
30-image detection dataset grid
Detection annotated results
Detection precision, recall, F1
Detection threshold experiment table
Detection timing results
Pose skeleton results
Posture classification results
Angle-based analysis
Face recognition database
Face recognition results
Face tolerance experiment
Distance histogram
t-SNE plot
Integrated video frames
Critical analysis
References
Group contribution table
15. Recommended Run Order Summary
1. Mount Google Drive
2. Install libraries
3. Define BASE_DIR paths
4. Create folder structure
5. Upload raw images/video
6. Resize images
7. Verify image counts
8. Run person detection
9. Run pose estimation
10. Run posture classification
11. Run face recognition
12. Run embedding analysis
13. Run video integration
14. Complete reflection and report

16. Contact / Maintainer
Project: CampusEye

Environment: Google Colab

Dataset Location: Google Drive /MyDrive/CampusEye/

You can save this as:

README.md
/content/drive/MyDrive/CampusEye/README.md






