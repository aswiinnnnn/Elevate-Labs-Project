# Plant Disease Detection from Leaf Images

## Abstract
This project aims to classify plant diseases from leaf images using convolutional neural networks (CNN). The model is trained on the PlantVillage dataset to accurately identify common diseases in crops like tomato, potato, and corn. The trained model achieves high accuracy, demonstrating the effectiveness of deep learning in agricultural disease diagnosis.

## Introduction
Plant diseases significantly affect crop yield and quality globally. Early and accurate detection of diseases is crucial for effective management and treatment. This project uses image recognition techniques to classify diseases from leaf images, providing a non-invasive and automated solution for farmers and agronomists.

## Tools Used
- Python
- TensorFlow and Keras for building and training CNN models
- OpenCV for image processing
- Matplotlib for data visualization
- Streamlit for creating a web app interface

## Steps Involved in Building the Project
1. **Dataset Preparation:** Used the PlantVillage dataset containing labeled images of healthy and diseased leaves.
2. **Image Preprocessing:** Images were resized to 256x256 pixels and converted to numpy arrays. The pixel values were normalized.
3. **Data Splitting:** Dataset was split into training, validation, and test sets.
4. **Model Architecture:** A CNN model with convolutional, max-pooling, flatten, and dense layers was built.
5. **Model Compilation:** The model was compiled with categorical crossentropy loss and Adam optimizer.
6. **Model Training:** The model was trained for 50 epochs with batch size 128, monitoring accuracy and loss.
7. **Model Evaluation:** Accuracy and loss curves were plotted to evaluate performance.
8. **Model Saving:** The trained model was saved for deployment.
9. **Deployment:** A Streamlit app was created to upload leaf images and predict diseases using the trained model.

## Conclusion
The project successfully demonstrates plant disease detection using CNNs on leaf images. The model achieved high accuracy and can be used as a practical tool for early disease diagnosis in agriculture, helping to reduce crop losses and improve productivity.

---

*Report generated based on the Plant Disease Detection project using Python and deep learning.*
