# Nail Disease Detection Using Machine Learning 💅

## About the Project

This project is about building a machine learning application that can identify different nail conditions from images.

I developed this project to explore how machine learning and image processing can be used in healthcare-related applications. The model is trained on a dataset containing images of different nail conditions and uses image classification to predict the category of a selected image.

To make the application easier to use, I added a feature where users can select an image from the available sample images instead of uploading their own photographs.

## What Does This Project Do?

- Classifies nail images into six different categories.
- Uses image preprocessing before making predictions.
- Applies a pre-trained MobileNetV2 model for image classification.
- Allows users to select images from predefined options.
- Displays the selected image along with the prediction.
- Provides a simple interface using Streamlit.

## Nail Conditions Included

The dataset contains the following six categories:

1. Healthy Nail
2. Acral Lentiginous Melanoma
3. Onychogryphosis
4. Blue Finger
5. Clubbing
6. Pitting

## Tools and Technologies

- Python
- Pandas and NumPy
- TensorFlow and Keras
- MobileNetV2
- OpenCV
- Matplotlib
- Streamlit
- Scikit-learn

## How I Built This Project

**1. Dataset Collection**

I used a categorized nail image dataset containing separate training and validation folders for the six classes.

**2. Data Preprocessing**

Images were resized to 224 × 224 pixels and normalized so they could be used by the model. Image augmentation was also applied to the training data.

**3. Model Building**

I used MobileNetV2 with transfer learning. Instead of building a CNN completely from scratch, I used its pre-trained image feature extraction capabilities and added classification layers for my six categories.

**4. Model Training**

The model was trained using the training dataset and evaluated using the validation dataset.

**5. Application Development**

I used Streamlit to create the application interface. Users can select a nail image from the available samples, preview it and click the prediction button to see the model's result.

## Project Structure

```text
Nail-Disease-Detection/
│
├── dataset/
│   ├── train/
│   └── validation/
│
├── sample_images/
│
├── train_model.py
├── predict.py
├── app.py
├── nail_disease_model.h5
└── requirements.txt
```

## Installation and Running

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/Nail-Disease-Detection.git
```

**Step 2: Open the project folder**

```bash
cd Nail-Disease-Detection
```

**Step 3: Install the required libraries**

```bash
pip install -r requirements.txt
```

**Step 4: Train the model**

```bash
python train_model.py
```

**Step 5: Start the application**

```bash
streamlit run app.py
```

## What I Learned

While working on this project, I got practical experience with:

- Working with image datasets.
- Image preprocessing and augmentation.
- Understanding transfer learning and CNN architectures.
- Training and evaluating an image classification model.
- Connecting a trained ML model with a user interface.
- Building an interactive application using Streamlit.

## Future Improvements

I would like to improve this project further by adding:

- More nail condition categories.
- Better model performance through fine-tuning.
- Prediction confidence scores.
- A history section to maintain previous predictions.
- More information about the classified nail conditions.
- A more detailed and user-friendly dashboard.

## Disclaimer

This project is developed for educational purposes only. The predictions are experimental and should not be treated as medical diagnoses. A qualified healthcare professional should be consulted for proper medical evaluation.

