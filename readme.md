# 🚀 Amazon Reviews Sentiment Analysis with Bi-LSTM & Word2Vec

This project implements a deep learning pipeline to classify English Amazon customer reviews.Unlike standard rating predictors, this model focuses on sentiment polarity by mapping 1-5 star ratings into a 3-class system (1 and 2 stars -> Bad, 3 stars -> Neutral, 4 and 5 stars -> Good).By leveraging **Bidirectional LSTM** architecture and custom-trained **Word2Vec** embeddings, the model achieves robust performance on real-world, imbalanced data.

---

## 📌 Project Highlights
* **Accuracy:** ~78.3%
* **Macro F1-Score:** ~0.71
* **Architecture:** Multi-layer Bidirectional LSTM
* **Embeddings:** Custom-trained Word2Vec (Gensim)
* **Optimization:** Early Stopping, Model Checkpointing, and Class Weighting

---

## 🏗️ Model Architecture
The model is designed to capture complex contextual dependencies and semantic nuances in the Turkish language:

* **Embedding Layer:** Maps word IDs into 100-dimensional dense vectors using weights from a custom-trained Word2Vec model.
* **Bidirectional LSTM (2 Layers):** Processes review sequences in both forward and backward directions to capture full context.
* **Batch Normalization:** Stabilizes the internal data flow, leading to faster and more stable training.
* **FC1 & ReLU:** A hidden linear layer that fuses LSTM features with non-linear activation.
* **Dropout (0.5):** A regularization layer that prevents overfitting by randomly deactivating neurons.
* **Output Layer:** Maps the final features to the 3 target sentiment classes.

---

## 🧪 Training & Optimization Strategy
To handle typical NLP challenges like class imbalance and overfitting, the following techniques were implemented:

* **Class Weighting [1.0, 2.5, 1.0]:** Since the "Neutral" class had 50% less data, custom weights were added to the `CrossEntropyLoss` function to penalize Neutral misclassifications more heavily.
* **Early Stopping:** Automatically stops training when validation loss stops improving (Patience: 2), ensuring we save the "Best Model" rather than the "Last Model."
* **ReduceLROnPlateau:** Dynamically reduces the learning rate when the model's performance plateaus.

---

## 📊 Performance Metrics

| Class | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **Bad** | 0.75 | 0.92 | 0.83 | 16,000 |
| **Neutral** | 0.60 | 0.34 | 0.43 | 8,000 |
| **Good** | 0.88 | 0.86 | 0.87 | 16,000 |
| **Overall Accuracy** | | | **78%** | 40,000 |

> **Note:** The use of Class Weights improved the Neutral recall from 31% to 34%, showing better sensitivity to the minority class.

---

## 🛠️ Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)[EfeKaramese]/amazon-sentiment-analysis.git
   cd amazon-sentiment-analysis

2. **Install Dependencies:**

    pip install -r requirements.txt

## 🖼️ Visualizations

### Training and Test Success
![Training History](images/training_performance.png)

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### 👨‍💻 Author

Efe Karameşe

Linkedin: [https://www.linkedin.com/in/efe-karamese-8376492ba/]