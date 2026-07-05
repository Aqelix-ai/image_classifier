# Parking Space Image Classifier

A machine learning image classifier that detects whether a parking space is **empty** or **occupied** using a Support Vector Machine (SVM).

## Features

* Classifies parking spaces into:

  * 🟢 **Empty**
  * 🚗 **Not Empty**
* Image preprocessing with **scikit-image**
* Model training using **Scikit-learn**
* Hyperparameter tuning with **GridSearchCV**
* Trained model saved as `model.p` for future inference

## Tech Stack

* Python
* NumPy
* scikit-image
* Scikit-learn
* Pickle

## Project Structure

```text
.
├── model.p              # Trained SVM model
├── classifier.py             # Model training script
├── dataset/
│   ├── empty/
│   └── not_empty/
└── README.md
```

## Workflow

1. Load parking space images.
2. Resize and preprocess images.
3. Split the dataset into training and testing sets.
4. Train an SVM classifier.
5. Tune hyperparameters using `GridSearchCV`.
6. Evaluate the model using classification accuracy.
7. Save the trained model as `model.p`.

## Future Improvements

* Increase dataset diversity for better generalization.
* Replace the SVM with a CNN for improved performance.
* Integrate the classifier into a real-time smart parking system.

---

Feel free to fork this repository, open issues, or submit pull requests. Contributions are always welcome!
