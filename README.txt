Urban Sound Classification 

About the Project
This project focuses on classifying urban environmental sounds into 10 categories (e.g., dog bark, siren, car horn, drilling, street music) using the UrbanSound8K dataset. The system applies noise reduction, extracts MFCC features with librosa, and trains a Conv1D deep learning model to achieve ~89% accuracy. It also supports real-time audio recording and prediction.

📂 Files Included

→Main code file for preprocessing, model training, and testing.
→ Exploratory Data Analysis on the dataset (visualizations, feature insights).
→ Contains the official link to the UrbanSound8K dataset.
→ Detailed report covering methodology, system design, results, and applications.

📊 Dataset
UrbanSound8K Dataset: Download Here
Contains 8732 labeled sound excerpts (≤ 4s) from 10 classes.

🚀 Features
Noise reduction for cleaner inputs.
MFCC-based feature extraction.
Conv1D deep learning model for classification.
Real-time sound prediction with live audio.

🛠️ Technologies Used
Python, Jupyter Notebook
librosa, noisereduce, numpy, pandas, matplotlib
TensorFlow/Keras for deep learning
