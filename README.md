# Google Street View Landmark Recognition

## 📌 Project Overview

Google Street View Landmark Recognition is a Deep Learning project that identifies famous landmarks from street-view images using a Convolutional Neural Network (CNN). The project is implemented in Python using PyTorch and applies transfer learning with a pre-trained model for accurate landmark classification.

## problem statement, approaches and business solution 
  Problem: Identifying landmarks from images manually can be difficult and time-consuming.

Approach: Image preprocessing, augmentation, CNN transfer learning and classification.

Business Solution: Potential applications in tourism, location-based services and image classification.

---

## 🚀 Features

- Landmark image classification
- Transfer learning using a pre-trained CNN
- Image preprocessing and augmentation
- Train, validation, and test dataset splitting
- Model training and evaluation
- Accuracy and loss visualization
- GPU (CUDA) support

---

## 🛠️ Technologies Used

- Python 3
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Pillow (PIL)
- Kaggle API
- Jupyter Notebook

---

## 📂 Dataset

The project uses the **Google Landmarks Dataset** available on Kaggle.

Download the dataset:

```bash
pip install kaggle
kaggle datasets download -d google/google-landmarks-dataset
```

Extract the downloaded dataset into the project directory before running the notebook.

---

## 📁 Project Structure

```text
Google-Street-View-Landmark-Recognition/
│
├── Google_Street_View_Landmark_Recogition.ipynb
├── dataset/
├── images/
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Google-Street-View-Landmark-Recognition.git
```

Move into the project folder:

```bash
cd Google-Street-View-Landmark-Recognition
```

Install the required packages:

```bash
pip install torch torchvision numpy matplotlib pillow kaggle
```

---

## ▶️ Running the Project

Launch the notebook:

```bash
jupyter notebook Google_Street_View_Landmark_Recogition.ipynb
```

Run all notebook cells in order.

---

## 🧠 Workflow

1. Install required libraries
2. Download the Google Landmarks Dataset
3. Preprocess the images
4. Apply data augmentation
5. Load the dataset using PyTorch DataLoader
6. Load a pre-trained CNN model
7. Train the model
8. Validate the model
9. Test the model
10. Predict landmarks from input images

---

## 📊 Output

The project generates:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss
- Landmark Predictions
- Performance Graphs

---

## 📸 Results

Add your screenshots here.

```
images/
├── dataset_sample.png
├── training_graph.png
├── prediction_result.png
```

---

## 🔮 Future Enhancements

- Increase the number of landmark classes
- Improve accuracy using EfficientNet or Vision Transformer
- Real-time landmark recognition
- Deploy with Flask or Streamlit
- Mobile application support
---


## 📜 License

This project is developed for educational and learning purposes.
