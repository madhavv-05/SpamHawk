# 🦅 SpamHawk — SMS Spam Classifier  
![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Build-Stable-success.svg)
![ML](https://img.shields.io/badge/Machine%20Learning-NLP-orange.svg)

---

## 📖 Overview
**SpamHawk** is a machine learning–based SMS spam detection system built using **Python**, **NLP**, and **supervised learning algorithms**.  
It classifies messages as *Spam* or *Ham (Legitimate)* by learning textual patterns, token frequencies, and semantic relationships.  

SpamHawk is lightweight, fast, and easily deployable—ideal for mobile communication filters, email systems, and chatbot security.

---

## 🧭 Objective
To develop a system that:
- Detects and blocks spam or fraudulent messages.
- Enhances message security and user trust.
- Demonstrates a scalable application of **AI and NLP** in real-world communication filtering.

---

## 🧠 System Architecture
```
            ┌────────────────────────────┐
            │     Data Collection        │
            │ (Kaggle SMS Dataset)       │
            └────────────┬───────────────┘
                         │
                         ▼
            ┌────────────────────────────┐
            │     Data Preprocessing     │
            │  (cleaning, tokenization,  │
            │   stopword removal, TF-IDF)│
            └────────────┬───────────────┘
                         │
                         ▼
            ┌────────────────────────────┐
            │     Model Training         │
            │  (Multinomial Naive Bayes) │
            └────────────┬───────────────┘
                         │
                         ▼
            ┌────────────────────────────┐
            │      Evaluation            │
            │  (Accuracy, Precision, F1) │
            └────────────┬───────────────┘
                         │
                         ▼
            ┌────────────────────────────┐
            │      Prediction API        │
            │   Classifies New Messages  │
            └────────────────────────────┘
```

---

## ⚙️ Technologies Used
| Category | Tools / Libraries |
|-----------|------------------|
| **Language** | Python |
| **Data Handling** | Pandas, NumPy |
| **NLP** | NLTK, Scikit-learn |
| **ML Algorithms** | Multinomial Naive Bayes, Logistic Regression, SVM |
| **Visualization** | Matplotlib, Seaborn |
| **Deployment (optional)** | Streamlit |
| **Dataset Source** | [Kaggle SMS Spam Collection Dataset](https://www.kaggle.com/uciml/sms-spam-collection-dataset) |

---

## 🧩 Model Description
- **Feature Extraction:** TF-IDF (Term Frequency–Inverse Document Frequency)  
- **Algorithm Used:** Multinomial Naive Bayes  
- **Alternative Models:** Logistic Regression, SVM  
- **Why Naive Bayes?**  
  Efficient for word frequency–based text data and performs exceptionally well on short messages.  

---

## 🧹 Dataset and Preprocessing
**Dataset:** ~5,500 labeled messages (Spam / Ham).  
**Preprocessing Pipeline:**
1. Remove punctuation, numbers, and special symbols.  
2. Convert text to lowercase.  
3. Tokenize messages into words.  
4. Remove stopwords.  
5. Transform using **TF-IDF vectorization** to highlight meaningful terms.

---

## 📊 Model Performance
| Metric | Score |
|--------|--------|
| **Accuracy** | 97–98% |
| **Precision** | High for both Spam & Ham |
| **Recall** | Excellent Spam detection |
| **F1-Score** | Balanced and consistent |

Confusion matrix confirms minimal false positives and negatives.  
The model generalizes well for real-world data.

---

## 📈 Visualizations
- 📉 Spam vs. Ham Distribution  
- ☁️ Word Clouds for Spam & Ham  
- 🔥 Confusion Matrix Heatmap  
- 📊 Accuracy and Loss Curves  

These help interpret model behavior and validate preprocessing effectiveness.

---

## 🔄 Implementation Flow
1. Import dataset and required libraries.  
2. Perform cleaning, tokenization, and stopword removal.  
3. Apply TF-IDF feature extraction.  
4. Split data into training/testing sets.  
5. Train Naive Bayes classifier.  
6. Evaluate metrics and visualize results.  
7. *(Optional)* Deploy interactive Streamlit UI for real-time testing.

---

## 🏁 Results
- **Accuracy:** ~98%  
- **Precision:** Strong across both classes  
- **Recall:** High Spam recognition rate  
- **Performance:** Consistent with minimal overfitting  

The model efficiently identifies spam messages with near-human accuracy.

---

## 💡 Applications
- 📱 **Mobile SMS Filtering**
- 📧 **Email Spam Detection**
- 🏢 **Enterprise Communication Security**
- 🤖 **Chatbot Input Validation**

---

## 🚀 Future Enhancements
- Integrate **Deep Learning models** (LSTM, GRU, Transformers).  
- Extend support to **multilingual SMS datasets**.  
- Deploy **REST API** for real-time message scanning.  
- Add **continuous retraining** to adapt to evolving spam patterns.

---

## 🧭 How to Run

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/madhavv-05/SpamHawk.git
cd SpamHawk
```

### 2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Run Model Script
```bash
python spamhawk.py
```

### 4️⃣ Launch Streamlit App (Optional)
```bash
streamlit run app.py
```

---

## 🧪 Example Output
```
Input: "Congratulations! You’ve won a free iPhone. Click here to claim."
Output: SPAM 🚫

Input: "Meeting at 6 PM. Don’t forget the files."
Output: HAM ✅
```

---

## 📚 References
1. [Kaggle - SMS Spam Collection Dataset](https://www.kaggle.com/uciml/sms-spam-collection-dataset)  
2. [CampusX - SMS Spam Classifier](https://github.com/campusx-official/sms-spam-classifier)  
3. [Towards SMS Spam Filtering - ResearchGate](https://www.researchgate.net/publication/258514273_Towards_SMS_Spam_Filtering_Results_under_a_New_Dataset)  
4. [Applied Sciences (2022/2023) – GRU+CNN Deep Model](https://www.mdpi.com/2076-3417/14/24/11804)  
5. [Optimizing SMS Spam Detection Using ML (2023)](https://jurnal.itscience.org/index.php/CNAPC/article/view/4822)  
6. [Enhancing Spam Detection Using GPT-3 + Ensemble (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10146782/)  

---

## 👨‍💻 Author
**Madhav Gupta**  
🎓 Final Year CSE Student | 💻 Backend Developer | ☁️ Cloud & DevOps Enthusiast  
📧 [madhav87308@gmail.com](mailto:madhav87308@gmail.com)  
🔗 [LinkedIn](https://www.linkedin.com/in/madhav-gupta-9983ba249/)  
💻 [GitHub](https://github.com/madhavv-05)

---

## 🪪 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---
⭐ *If you found this project useful, consider giving it a star on GitHub!* ⭐
