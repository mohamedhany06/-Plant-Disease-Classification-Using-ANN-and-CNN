# Plant Disease Classification Using ANN and CNN

## Project Overview
This project develops and compares two deep learning architectures—**Artificial Neural Network (ANN)** and **Convolutional Neural Network (CNN)**—for multiclass image classification of plant leaf diseases using the **PlantVillage** dataset.

## Dataset
- **Source:** Kaggle (`emmarex/plantdisease`)
- **Total Images:** 20,638 images across 15 classes
- **Image Resolution:** `224 × 224` pixels
- **Data Split:**
  - Training: 70% (14,447 images)
  - Validation: 15%
  - Testing: 15%

## Technologies & Libraries
- **Python**
- **TensorFlow / Keras**
- **NumPy**
- **Matplotlib & Seaborn**
- **Scikit-learn** (Classification Report & Confusion Matrix)
- **KaggleHub**

## Key Features
- Efficient data loading pipeline using `tf.data` (`cache`, `shuffle`, `prefetch`, `AUTOTUNE`).
- Sample visualization of leaf classes before training.
- Building and comparing ANN vs. CNN models with regularization and `EarlyStopping`.
- Evaluation using classification metrics and confusion matrices.

## How to Run
1. Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook**.
2. Ensure the dataset is downloaded automatically via `kagglehub` (already included in the first cell).
3. Run all cells sequentially.

## Author
**Mohamed Hany **  

تحب أساعدك كمان في كتابة بوست LinkedIn للبروجيكت ده أو مراجعة باقي كود الـ ANN و الـ CNN لو لسه هتضيفه في النوت بوك؟
