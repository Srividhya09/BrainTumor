# Brain Tumor Detection using X-Ray Images

A Deep Learning-based GUI application for detecting and segmenting brain tumors from X-Ray/MRI images using Convolutional Neural Networks (CNN).

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Dataset](#dataset)
- [Technologies Used](#technologies-used)
- [Model Architecture](#model-architecture)
- [Installation](#installation)
- [How to Run](#how-to-run)
- [Usage Guide](#usage-guide)
- [Screenshots](#screenshots)
- [Output Results](#output-results)
- [License](#license)

---

## 🔍 Overview

This project implements a computer vision system for automatic brain tumor detection and segmentation. It uses a GUI-based interface built with Tkinter that allows users to:

- Upload and preprocess brain X-ray/MRI images dataset
- Train a CNN model for tumor classification
- Classify new images as Tumor or No Tumor
- Segment and visualize tumor regions
- View training performance graphs

---

## ✨ Features

1. **Dataset Upload**: Browse and load brain tumor image dataset
2. **Preprocessing**: Automatic image resizing, normalization, and feature extraction
3. **CNN Training**: Train a custom Convolutional Neural Network model
4. **Tumor Classification**: Classify brain images as "Tumor Detected" or "No Tumor Detected"
5. **Tumor Segmentation**: Segment and isolate tumor regions from the image
6. **Edge Detection**: Visualize tumor boundaries using edge detection
7. **Performance Graph**: Display training accuracy and loss graphs

---

## 📂 Project Structure

```
BrainTumor/
├── BrainTumor.py               # Main application with GUI
├── run.bat                     # Windows batch file to run the application
├── README.md                   # Project documentation
├── myimg.png                   # Temporary segmented image
├── test1.png                   # Temporary test image
├── Model/                      # Trained model files
│   ├── model.json              # CNN model architecture
│   ├── model_weights.h5        # CNN model weights
│   ├── segmented_model.json    # Segmentation model architecture
│   ├── segmented_weights.h5    # Segmentation model weights
│   ├── history.pckl            # Training history
│   ├── myimg_data.txt.npy      # Preprocessed image data
│   └── myimg_label.txt.npy     # Image labels
├── testImages/                 # Test images for prediction
│   └── (12 test images)
└── brain_tumor_dataset/         # Training dataset (download from Google Drive)
    ├── no/                     # Images without tumor
    └── yes/                    # Images with tumor
```

---

## 📊 Dataset

The project uses a labeled dataset of brain MRI/X-Ray images:

- **brain_tumor_dataset/no/**: Images without brain tumors (class 0)
- **brain_tumor_dataset/yes/**: Images with brain tumors (class 1)

### Download Dataset:
The dataset is available for download from Google Drive. 

**Download Link:** [Brain Tumor Dataset](https://drive.google.com/drive/folders/1XduEXNCfYqADWjfPxFyvFJUCQQJUkd6C?usp=sharing)

### Dataset Setup:
1. Download the dataset from the Google Drive link above
2. Extract the downloaded folder
3. Create a `brain_tumor_dataset/` folder in the project directory
4. Inside `brain_tumor_dataset/`, create two subfolders:
   - `no/` - Copy images without tumors here
   - `yes/` - Copy images with tumors here

### Dataset Statistics:
- Total images: ~180+ images
- Image formats: JPG, JPEG, PNG
- Images are resized to 128x128 pixels during preprocessing

---

## 🛠 Technologies Used

| Category | Technology |
|----------|------------|
| **Language** | Python 3.x |
| **GUI** | Tkinter |
| **Deep Learning** | Keras, TensorFlow |
| **Image Processing** | OpenCV (cv2) |
| **Machine Learning** | Scikit-learn |
| **Data Processing** | NumPy |
| **Visualization** | Matplotlib |

### Key Python Libraries:
- `tkinter` - GUI development
- `keras` - Deep learning framework
- `tensorflow` - TensorFlow backend
- `opencv-python` - Image processing
- `numpy` - Numerical computing
- `scikit-learn` - Machine learning utilities
- `matplotlib` - Plotting and visualization

---

## 🧠 Model Architecture

### Classification CNN Model:
```
┌─────────────────────────────────────┐
│         Input: 128×128×1            │
├─────────────────────────────────────┤
│  Conv2D (32 filters, 3×3)          │
│  Activation: ReLU                  │
│  MaxPooling2D (2×2)                │
├─────────────────────────────────────┤
│  Conv2D (32 filters, 3×3)          │
│  Activation: ReLU                  │
│  MaxPooling2D (2×2)                │
├─────────────────────────────────────┤
│  Flatten                            │
├─────────────────────────────────────┤
│  Dense (128 neurons)                │
│  Activation: ReLU                  │
├─────────────────────────────────────┤
│  Dense (2 neurons)                  │
│  Activation: Softmax                │
└─────────────────────────────────────┘
```

### Training Configuration:
- **Optimizer**: Adam
- **Loss Function**: Categorical Crossentropy
- **Batch Size**: 16
- **Epochs**: 10
- **Validation Split**: 20%

---

## 💻 Installation

### Prerequisites:
1. Python 3.x installed
2. pip package manager

### Install Required Packages:

```
bash
pip install keras
pip install tensorflow
pip install opencv-python
pip install numpy
pip install scikit-learn
pip install matplotlib
```

Or install all dependencies at once:

```
bash
pip install keras tensorflow opencv-python numpy scikit-learn matplotlib
```

---

## ▶️ How to Run

### Option 1: Run using batch file (Windows)
```
Double-click on run.bat
```

### Option 2: Run using Python directly
```
bash
python BrainTumor.py
```

---

## 📖 Usage Guide

### Step 1: Launch the Application
Run the application using either method above. The GUI window will appear.

### Step 2: Upload Dataset
1. Click **"Upload Tumor X-Ray Images Dataset"**
2. Select the `brain_tumor_dataset` folder
3. The dataset path will be displayed in the text area

### Step 3: Preprocess Dataset
1. Click **"Dataset Preprocessing & Features Extraction"**
2. Wait for images to be processed
3. View the total number of images and classes loaded

### Step 4: Train Model
1. Click **"Trained CNN Brain Tumor Detection Model"**
2. The CNN model will be trained (or loaded if pre-trained)
3. View the training accuracy in the console/text area

### Step 5: Classify/Test Images
1. Click **"Brain Tumor Segmentation & Classification"**
2. Select an image from the `testImages` folder
3. View the classification result:
   - If **No Tumor**: Display the image with "No Tumor Detected" label
   - If **Tumor**: Display original image, segmented tumor, and edge-detected image

### Step 6: View Training Graph
1. Click **"Training Accuracy Graph"**
2. View the accuracy and loss curves

---

## 📸 Screenshots

The application features a GUI with:
- **Title**: "Identifying Brain Tumor using X-Ray Images"
- **Text Area**: Display logs and results
- **Buttons**:
  - Upload Tumor X-Ray Images Dataset
  - Dataset Preprocessing & Features Extraction
  - Trained CNN Brain Tumor Detection Model
  - Brain Tumor Segmentation & Classification
  - Training Accuracy Graph
- **Background**: Turquoise color scheme

---

## 📈 Output Results

### Classification Output:
- **Class 0**: "No Tumor Detected" - Green/yellow text overlay
- **Class 1**: "Tumor Detected" - Green/yellow text overlay

### Additional Outputs (for Tumor cases):
1. **Segmented Image**: Tumor region isolated in white
2. **Edge Detected Image**: Tumor boundaries highlighted in red/yellow

---

## ⚠️ Important Notes

1. **Pre-trained Models**: The Model folder contains pre-trained weights. Training from scratch takes ~5-10 minutes depending on system specs.
2. **Image Format**: Supports JPG, JPEG, and PNG formats
3. **First Run**: On first run, the preprocessing step may take time to process all images
4. **Dataset**: Ensure the brain_tumor_dataset folder contains both 'no' and 'yes' subdirectories

---

## 📝 License

This project is for educational and research purposes. Please consult with medical professionals before using any automated diagnostic tools in real medical applications.

---

## 👨‍💻 Author

Brain Tumor Detection Project using Deep Learning and Computer Vision

---

## 🔗 References

- Keras Documentation: https://keras.io/
- OpenCV Documentation: https://opencv.org/
- TensorFlow Documentation: https://www.tensorflow.org/
