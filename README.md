# Face Emotion Detection Application

A deep learning web application designed to detect facial emotions from images or facial input.

The project includes model training, a trained emotion detection model, a web application, and deployment configuration files.

## Features

- Detect facial emotions
- Deep learning-based emotion classification
- Trained emotion detection model included
- Web application interface
- Model training script
- Deployment configuration for Render

## Technologies Used

- Python
- Deep Learning
- TensorFlow / Keras
- Flask
- HTML
- CSS

## Project Structure

```text
FACE_DETECTION/
├── templates/                 # HTML templates
├── Procfile                   # Deployment configuration
├── emotion_model.h5           # Trained emotion detection model
├── link_web_app.txt.txt       # Hosted web application link
├── main_app.py                # Main application
├── render.yaml                # Render deployment configuration
├── requirements.txt           # Project dependencies
├── runtime.txt                # Python runtime configuration
├── student_records.db         # Application database
└── train_emotion_model.py     # Model training script
```

## How to Run Locally

1. Clone the repository:

```bash
git clone https://github.com/Tife-p/face-emotion-detection.git
```

2. Navigate into the project directory:

```bash
cd face-emotion-detection/FACE_DETECTION
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Run the application:

```bash
python main_app.py
```

5. Open the local address displayed in your terminal in your browser.

## What I Learned

Through this project, I gained hands-on experience with deep learning, training and using an emotion detection model, building a Python web application, and preparing an application for deployment.

## Future Improvements

- Improve emotion detection accuracy
- Improve the user interface
- Add more emotion categories
- Improve error handling and input validation
- Further improve the deployed application

## Author

**Boluwatife Popoola**

Graduate in Industrial Mathematics (Computer Science Option)  
Interested in Frontend Development, AI, Automation and Data Analysis.
