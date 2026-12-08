# 🧠 CNN from Scratch – CIFAR-10 Image Classification

## 📌 Project Overview

This project implements and explores **Convolutional Neural Networks (CNNs)** using Python and TensorFlow/Keras to classify images from the CIFAR-10 dataset.

The project covers image preprocessing, convolution operations, pooling, CNN architecture, model training, data augmentation, transfer learning, and fine-tuning using MobileNetV2.

## 🎯 Project Objectives

- Understand CNN architecture and working principles.
- Load and preprocess the CIFAR-10 dataset.
- Perform convolution operations, padding, and strides.
- Understand Max Pooling and Average Pooling.
- Build and train CNN models from scratch.
- Apply data augmentation techniques.
- Implement transfer learning using MobileNetV2.
- Evaluate and compare different deep learning models.

## 📂 Project Structure

```text
CNN-CIFAR10-Image-Classification/
│
├── DL_PR_3.ipynb
├── README.md
└── requirements.txt
```

## 📊 Dataset Information

**Dataset:** CIFAR-10

CIFAR-10 contains 60,000 color images divided into 10 different classes.

| Dataset | Images |
|---|---:|
| Training Dataset | 50,000 |
| Testing Dataset | 10,000 |
| Image Size | 32 × 32 |
| Color Channels | 3 (RGB) |
| Number of Classes | 10 |

### Classes

1. Airplane
2. Automobile
3. Bird
4. Cat
5. Deer
6. Dog
7. Frog
8. Horse
9. Ship
10. Truck

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- TensorFlow
- Keras
- Scikit-learn
- SciPy

## 📚 Project Tasks

### Task A1: Data Loading, EDA & Preprocessing
- Load CIFAR-10 dataset.
- Display sample images.
- Explore image dimensions and data types.
- Normalize pixel values between 0 and 1.
- Convert labels into one-hot encoding.

### Task A2: Convolution Operation, Padding & Strides
- Perform convolution operations.
- Understand VALID and SAME padding.
- Explore different stride values.
- Visualize feature maps.
- Understand edge detection.

### Task A3: Pooling & CNN Architecture
- Implement Max Pooling.
- Implement Average Pooling.
- Understand Flatten layers.
- Build LeNet-5 architecture.
- Analyze model parameters.

### Task A4: CNN Training & Backpropagation
- Build a custom CNN architecture.
- Train the model using Adam optimizer.
- Apply categorical cross-entropy loss.
- Use Early Stopping.
- Apply ReduceLROnPlateau.
- Evaluate model performance.
- Generate a confusion matrix.

### Task A5: Data Augmentation
Apply different image augmentation techniques:

- Random Rotation
- Horizontal Flipping
- Zooming
- Width and Height Shifting
- Image Translation

Compare model performance with and without data augmentation.

### Task A6: Transfer Learning
- Implement MobileNetV2.
- Load pretrained ImageNet weights.
- Perform feature extraction.
- Freeze pretrained layers.
- Fine-tune the top 30 layers.
- Compare feature extraction and fine-tuning results.

### Additional Task: Residual Block
- Implement a residual connection.
- Use 1×1 convolution for shortcut projection.
- Combine feature maps using an Add layer.
- Apply ReLU activation.

## 🧪 Model Comparison

The project compares the following models:

1. LeNet-5
2. Custom CNN (Without Augmentation)
3. Custom CNN (With ImageDataGenerator)
4. CNN with Keras Augmentation Layers
5. MobileNetV2 Feature Extraction
6. MobileNetV2 Fine-Tuning

The notebook generates a comparison table containing test accuracy and model parameters.

## ⚙️ Installation

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib seaborn tensorflow scipy scikit-learn
```

## ▶️ How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/your-username/CNN-CIFAR10-Image-Classification.git
```

**Step 2:** Open the project folder.

```bash
cd CNN-CIFAR10-Image-Classification
```

**Step 3:** Install dependencies.

```bash
pip install -r requirements.txt
```

**Step 4:** Launch Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `DL_PR_3.ipynb` and run all cells sequentially.

The CIFAR-10 dataset will be downloaded automatically through TensorFlow/Keras when required.

## 📈 Expected Outputs

- CIFAR-10 sample image visualization.
- Pixel normalization graphs.
- Convolution and edge detection visualization.
- Feature map visualization.
- Max Pooling and Average Pooling outputs.
- CNN training and validation graphs.
- Confusion matrix.
- Data augmentation examples.
- MobileNetV2 training results.
- Final model comparison table.

## 📌 Results

Model performance is evaluated using:

- Training Accuracy
- Validation Accuracy
- Testing Accuracy
- Training Loss
- Validation Loss
- Confusion Matrix
- Total Model Parameters

**Note:** Actual accuracy values depend on the training environment, model configuration, and execution results. Run the notebook to obtain the final results.

## 🚀 Future Improvements

- Experiment with deeper CNN architectures.
- Implement ResNet and VGG models.
- Improve image classification accuracy.
- Deploy the trained model using Flask or Streamlit.
- Build a real-time image classification application.

## 👨‍💻 Author

**Prajapati Harshil**

Deep Learning | Machine Learning | Python

## ⭐ Acknowledgement

- CIFAR-10 Dataset
- TensorFlow and Keras Documentation
- Python Open-Source Community

---

⭐ If you find this project useful, don't forget to star the repository!