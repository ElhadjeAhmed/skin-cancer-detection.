<p align="center">
  <img src="images/banner.png" width="800">
</p>
# skin-cancer-detection.
Deep learning project that classifies 7 types of skin lesions from dermatoscopic images using a CNN (TensorFlow/Keras) on the HAM10000 dataset.
## Dataset
[HAM10000 (Skin Cancer MNIST)](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000),
28x28 RGB version. Classes:
- akiec: Actinic keratoses and intraepithelial carcinoma
- bcc: Basal cell carcinoma
- bkl: Benign keratosis-like lesions
- df: Dermatofibroma
- mel: Melanoma
- nv: Melanocytic nevi
- vasc: Vascular lesions

## Approach
- Handled class imbalance with random oversampling
- CNN with convolutional, batch normalization, dropout and dense layers
- Trained with the Adamax optimizer and learning rate reduction
- Evaluated with accuracy, loss curves and a confusion matrix
- Exported the model to `.h5` and TensorFlow Lite (`.tflite`)

## Tech stack
Python, TensorFlow/Keras, scikit-learn, imbalanced-learn, NumPy, Pandas,
Matplotlib, Seaborn

## How to run
1. Download the dataset from Kaggle
2. Install requirements: `pip install -r requirements.txt`
3. Open `skin-cancer-detection.ipynb` and run all cells

## Disclaimer
This is an educational project and must not be used for medical diagnosis.
Consult a qualified dermatologist for any skin concerns.
