# Preserving Heritage, Enhancing Tourism with AI

This project explores how **Deep Learning** and **Neural Collaborative Filtering (NCF)** can support cultural heritage and tourism through two complementary approaches:

- 🏛️ **Part 1 – Deep Learning for Architectural Heritage**  
  A ResNet50-based transfer learning model classifies architectural elements from images using data augmentation and fine-tuning.

- 🧭 **Part 2 – Neural Recommender System for Tourist Attractions**  
  A Neural Collaborative Filtering model predicts user ratings and recommends tourism attractions using embedding layers and a neural network.

All implementation is contained in the Jupyter notebook:

> **`Preserving_Heritage__Enhancing_Tourism_with_AI.ipynb`**

---

## 📌 1. Project Objectives

### **1. Recognize architectural heritage using Deep Learning**
- Classify architecture-related images.
- Use **transfer learning (ResNet50)** with ImageNet weights.
- Improve generalization via **data augmentation**.
- Perform **fine-tuning** for better accuracy.

### **2. Enhance tourism through intelligent recommendations**
- Predict user preferences from rating data.
- Build a **Neural Collaborative Filtering (NCF)** model.
- Achieve accurate recommendations using embeddings + MLP.
- Evaluate using regression metrics (MAE, MSE).

---

## 📁 2. Repository Structure

preserving-heritage-tourism-ai/
├── Preserving_Heritage__Enhancing_Tourism_with_AI.ipynb
├── requirements.txt
├── README.md
├── data/                         # Datasets (tracked via Git LFS)
│   ├── dataset_hist_structures 2.zip
│   ├── tourism_rating.csv
│   ├── tourism_with_id.xlsx
│   └── user.csv
└── .gitattributes               # Git LFS configuration

### ⚠️ Note about datasets  
Datasets are included in the repository and stored through **Git LFS (Large File Storage)** due to size constraints.

If cloning the repository, ensure Git LFS is installed:

```bash
brew install git-lfs
git lfs install

🛠️ 3. Setup & Installation

Python environment

Use Python 3.9+.

python3 -m venv .venv
source .venv/bin/activate   # Mac / Linux
# On Windows:
# .venv\Scripts\activate

Install dependencies

pip install -r requirements.txt

▶️ 4. How to Run the Notebook

Launch Jupyter:
jupyter notebook

Open:
Preserving_Heritage__Enhancing_Tourism_with_AI.ipynb

Run all cells in sequence.
Make sure the dataset paths inside the notebook remain correct.

🏛️ 5. Part 1 – Deep Learning for Architectural Heritage

This section uses ResNet50 with ImageNet weights as a feature extractor, adding custom dense layers for classification.

Key steps
	•	Load and preprocess image dataset.
	•	Apply data augmentation (rotations, flips, zoom, etc.).
	•	Train with the base model frozen, then fine-tune deeper layers.
	•	Monitor training/validation accuracy and loss.

Results
	•	Validation accuracy reached approximately ~67%.
	•	Data augmentation greatly reduced overfitting.
	•	Fine-tuning unlocked architecture-specific visual learning.

Interpretation

The model learns distinct architectural features such as:
	•	arches
	•	domes
	•	facades
	•	geometric patterns

Transfer learning proves effective even with limited data.

⸻

🧭 6. Part 2 – Neural Collaborative Filtering Recommender

This section builds a Neural Collaborative Filtering (NCF) model to predict tourist attraction ratings.

Dataset characteristics
	•	~9,921 user–place interactions
	•	~300 users
	•	~437 unique attractions
	•	Ratings typically from 0 to 5

Model architecture
	•	User embeddings
	•	Place embeddings
	•	Concatenation → Dense layers (MLP) → Rating prediction
	•	Loss: MAE or MSE
	•	Optimizer: Adam

Performance
	•	Validation MAE ≈ 0.24, indicating highly accurate predictions.
	•	Training curves stable → no significant overfitting.
	•	Recommendations align well with user preferences.

⸻

🧩 7. Key Takeaways

Deep Learning (Computer Vision)
	•	Transfer learning with ResNet50 improves performance on small datasets.
	•	Data augmentation and fine-tuning significantly increase accuracy.
	•	The model reliably identifies architectural elements.

Neural Recommender System
	•	Embedding-based NCF yields strong predictive accuracy.
	•	Captures meaningful relationships between travelers and attractions.
	•	Useful for personalization in cultural tourism applications.

Overall

Together, both modules show how AI can:
	•	Help preserve cultural heritage through automated recognition.
	•	Enhance tourist experience with personalized recommendations.

⸻

📦 8. Requirements

See requirements.txt for full dependency list:
tensorflow
pandas
numpy
matplotlib
seaborn
scikit-learn
pillow

🙏 9. Acknowledgements

This project was developed as part of an academic learning journey focused on:
	•	Deep Learning
	•	Recommender Systems
	•	AI applications in cultural heritage and tourism
