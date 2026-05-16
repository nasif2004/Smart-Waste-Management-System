#  Smart Waste Management System Using AI

A machine learning project that automates waste classification into 
**Organic** and **Recyclable** categories using a hybrid deep learning 
and classical ML approach.

---

##  Project Overview

Manual waste sorting is inefficient and error-prone. This project 
explores how AI can automate the process using image classification — 
supporting smarter, more scalable recycling systems.

Multiple models were trained, evaluated, and compared to find the best 
performing approach.

---

##  Results

| Model | Accuracy |
|---|---|
| CNN (Standalone) | ~85% |
| Decision Tree | Lower |
| **CNN + SVM (Hybrid)** | **89.42%  Best** |

The hybrid CNN+SVM model outperformed all others by using CNN 
for feature extraction and SVM for final classification.

---

##  Technologies Used

- **Python** — core language
- **TensorFlow / Keras** — CNN model building and training
- **scikit-learn** — SVM, Decision Tree, model evaluation
- **DEAP** — Genetic Algorithm for optimisation
- **NumPy / Pandas** — data handling
- **Matplotlib / Seaborn** — visualisation and confusion matrices

---

##  Approach

1. **Data Preprocessing** — Image augmentation (rotation, zoom, 
   flipping, shear) and normalisation to improve generalisation
2. **CNN Training** — Multi-layer convolutional network trained for 
   binary classification (Organic vs Recyclable)
3. **Feature Extraction** — CNN used as a feature extractor; outputs 
   fed into classical ML models
4. **Model Comparison** — CNN, SVM, and Decision Tree evaluated and 
   compared using accuracy, precision, recall, and confusion matrices
5. **Hybrid Model** — CNN+SVM combination selected as the best 
   performing pipeline
6. **Genetic Algorithm** — Used for model optimisation

---

##  Dataset

The dataset contains labelled images split into:
- `TRAIN/` — Training images (Organic & Recyclable folders)
- `TEST/` — Test images (Organic & Recyclable folders)

> Dataset not included in this repository due to size. 
> A similar public dataset can be found on 
> [Kaggle - Waste Classification Data](https://www.kaggle.com/datasets/techsash/waste-classification-data).

---

##  How to Run

1. Clone the repository
```bash
   git clone https://github.com/yourusername/smart-waste-classification-ai
```

2. Install dependencies
```bash
   pip install tensorflow scikit-learn numpy matplotlib seaborn deap
```

3. Update the dataset paths in the notebook
```python
   train_dir = "your/path/to/DATASET/TRAIN"
   test_dir  = "your/path/to/DATASET/TEST"
```

4. Open and run the notebook
```bash
   jupyter notebook FINAL_YEAR_PROJECT_Complete.ipynb
```

---

##  Author

**Muhammad Nasif**  
BSc (Hons) Computer Science with Artificial Intelligence  
University of Greenwich  
