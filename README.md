# 👤 Face Detection System Using OpenCV

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Gradio-Web%20Interface-orange?logo=gradio&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-Array%20Processing-blue?logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-Beginner%20Level-brightgreen" />
</p>

## 🟦 1. Project Overview

The **Face Detection System Using OpenCV** is a Computer Vision project developed using Python and OpenCV to identify and detect human faces in digital images.

This project uses the **Haar Cascade Classifier**, a pretrained object detection method available in OpenCV, to locate faces in images.

The system converts images into grayscale, detects facial regions, draws bounding boxes around detected faces, displays the total number of faces, and saves the processed output.

Additionally, a **Gradio web interface** is developed to allow users to upload images and view face detection results interactively.

## 🎯 2. Project Objectives

- Understand fundamental concepts of Computer Vision.
- Load and process images using OpenCV.
- Convert RGB/BGR images into grayscale.
- Implement Haar Cascade face detection.
- Identify multiple faces in an image.
- Draw bounding boxes and labels around detected faces.
- Calculate the total number of detected faces.
- Display original and processed images.
- Build an interactive face detection application using Gradio.

## 🛠️ 3. Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| OpenCV | Image processing and face detection |
| NumPy | Image array manipulation |
| Matplotlib | Image visualization |
| Gradio | Interactive web application |
| Jupyter Notebook | Development environment |

## 🧠 4. Techniques & Methods Used

### 🔹 4.1 Image Processing Techniques

**1. Image Loading**

- Method: `cv2.imread()`
- Loads input images into OpenCV for processing.

**2. Color Space Conversion**

- Method: `cv2.cvtColor()`
- Converts BGR images into grayscale.
- Converts BGR images into RGB for visualization.

**3. Grayscale Conversion**

- Method: `cv2.COLOR_BGR2GRAY`
- Reduces image information to intensity values.
- Provides grayscale input for Haar Cascade detection.

### 🔹 4.2 Face Detection Technique

**Haar Cascade Classifier**

- Technique: Pretrained Haar Feature-based Cascade Classifier.
- Model: `haarcascade_frontalface_default.xml`
- Method: `detectMultiScale()`

It detects frontal human faces by evaluating Haar-like features through a cascade of classifiers.

**Important Parameters:**

| Parameter | Description |
|---|---|
| `scaleFactor=1.1` | Controls image size reduction between detection scales |
| `minNeighbors=5` | Filters weaker detections |
| `minSize=(30,30)` | Specifies minimum face detection size |

### 🔹 4.3 Image Annotation Techniques

**1. Bounding Box Detection**

- Method: `cv2.rectangle()`
- Draws rectangular boxes around detected faces.

**2. Text Annotation**

- Method: `cv2.putText()`
- Adds face labels and detection counts.

**3. Font Rendering**

- Method: `cv2.FONT_HERSHEY_SIMPLEX`
- Defines the font style for face labels.

### 🔹 4.4 Image Visualization Methods

- `plt.imshow()` – Displays images.
- `plt.subplots()` – Compares original and processed images.
- `plt.axis('off')` – Hides unnecessary axis information.

### 🔹 4.5 Output Processing

- `cv2.imwrite()` – Saves the processed image.
- `len(faces)` – Calculates the total number of detected faces.

### 🔹 4.6 Interactive Application

**Gradio Interface**

- `gr.Interface()` – Creates an interactive application.
- `gr.Image()` – Accepts image uploads and displays results.
- `gr.Textbox()` – Displays the detection summary.
- `app.launch()` – Launches the application.

## 🔄 5. Project Workflow

1. **Library Installation** – Install OpenCV, NumPy, Matplotlib and Gradio.
2. **Library Importing** – Import the required Python libraries.
3. **Model Loading** – Load the pretrained Haar Cascade XML classifier.
4. **Image Loading** – Read the input image.
5. **Image Preprocessing** – Convert the image into grayscale.
6. **Face Detection** – Apply the Haar Cascade classifier.
7. **Face Localization** – Extract face coordinates.
8. **Bounding Box Creation** – Draw rectangles around detected faces.
9. **Face Counting** – Calculate the number of detected faces.
10. **Visualization** – Display original and detected images.
11. **Output Saving** – Save the processed image.
12. **Application Development** – Create an interactive Gradio interface.

## 📂 6. Project Structure

```text
Face_Detection_Uing_OpenCV/
│
├── OpenCV_Face_Detection_Beginner.ipynb
│
├── sample_face.jpg
├── another_photo.jpg
├── empty.jpg
│
├── face_detection_output.jpg
│
└── README.md
```

## 📸 7. Project Output

The project generates the following outputs:

- Original input image.
- Grayscale image.
- Detected faces with green bounding boxes.
- Face labels and total face count.
- Comparison of original and detected images.
- Saved processed image.

**Sample Detection Output:**

![Face Detection Output](face_detection_output.jpg)

## 🌐 8. Interactive Application Using Gradio

An interactive application is developed using Gradio.

**Application Features:**

- Upload an image.
- Detect faces automatically.
- Display bounding boxes around detected faces.
- Show the total number of detected faces.
- Display a message when no faces are detected.

**Run the Gradio Application:**

```bash
pip install gradio opencv-python numpy
```

```bash
python app.py
```

*Note: The Gradio implementation is included in the Jupyter Notebook. Save that code separately as `app.py` if you want to launch it using the command above.*

## ⚠️ 9. Limitations

- Haar Cascade may miss faces that are turned sideways.
- Small faces can be difficult to detect.
- Poor lighting may affect detection accuracy.
- Occluded faces may not be detected correctly.
- False-positive detections may occur.

**Important:** This project performs face detection, not face recognition. It does not identify or verify a person's identity.

## 🎓 10. Learning Outcomes

Through this project, I gained practical knowledge of:

- Python programming for Computer Vision.
- Image processing using OpenCV.
- Haar Cascade Classifier implementation.
- Image preprocessing and color conversion.
- Face localization and bounding box visualization.
- Multiple face detection and counting.
- Interactive application development using Gradio.

## 🚀 11. Future Enhancements

- Implement face detection using DNN-based models.
- Explore more advanced face detection techniques such as MediaPipe.
- Extend the application to real-time webcam face detection.
- Improve detection performance under different lighting conditions.

## 👩‍💻 12. Author

**Bhuvaneshwari Rebba**

Aspiring Data Analyst | Python | SQL | Power BI | Machine Learning | Computer Vision

🔗 **GitHub:** [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)

---

<p align="center">
  ⭐ If you find this project useful, consider giving this repository a star!
</p>

<p align="center">
  <b>#Python #OpenCV #ComputerVision #FaceDetection #ImageProcessing #Gradio #MachineLearning</b>
</p>
