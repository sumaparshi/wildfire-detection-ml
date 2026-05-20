# Forest Fire Detection 🔥
Early detection of forest fires using Deep Learning and Computer Vision.

## What it does
Detects wildfire presence from images using multiple ML/DL models
and compares their performance.

## Models Used
- VGG16 (Transfer Learning)
- VGG19 (Transfer Learning)  
- Support Vector Machine (SVM)
- OpenCV HSV color-based fire detection

## Tech Stack
Python, TensorFlow, Keras, OpenCV, scikit-learn,
NumPy, pandas, matplotlib, seaborn

## Results
- VGG16 and VGG19 trained on fire/non-fire image dataset
- Models evaluated on Accuracy, Precision, Recall, F1-Score
- OpenCV detects fire regions using HSV color masking

## How to run
pip install -r requirements.txt
jupyter notebook ForestFireDetection.ipynb
