# Animal-Recognition-System
A web-based Animal Recognition System built using HTML, CSS, JavaScript, and TensorFlow.js. The application allows users to upload an image and recognizes animals using the pre-trained MobileNet deep learning model directly in the browser.

## Overview

The project demonstrates how machine learning models can be integrated into web applications without requiring a backend server for inference. TensorFlow.js loads the MobileNet model and predicts the animal present in an uploaded image.

**## Features**

- Upload images from your computer
- Real-time animal recognition
- Runs entirely in the browser
- Uses TensorFlow.js MobileNet pre-trained model
- Displays prediction labels with confidence scores
- Responsive and modern user interface
- No server-side prediction required

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- TensorFlow.js
- MobileNet Pre-trained Model

## How It Works

1. The user uploads an image.
2. TensorFlow.js loads the MobileNet model.
3. The uploaded image is analyzed.
4. Predictions are generated.
5. Animal-related predictions are filtered.
6. The recognized animal and confidence score are displayed.

## Usage

1. Open the application.
2. Click **Upload Image**.
3. Select an image containing an animal.
4. Wait for the model to process the image.
5. View the predicted animal and confidence score.

## Supported Animal Classes

The application filters predictions for common animals including:

- Dog
- Cat
- Bird
- Horse
- Cow
- Sheep
- Elephant
- Bear
- Zebra
- Giraffe
- Lion
- Tiger
- Wolf
- Fox
- Panda
- Rabbit
- Deer

  ## Future Improvements

- Support more animal species
- Camera integration
- Drag and drop image upload
- Dark/Light theme
- Top-5 prediction visualization
- Custom trained TensorFlow model
- Offline Progressive Web App support
- Image history

