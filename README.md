# 🏥 Clinical AI Enhancer

### *Transforming Medical Documentation with State-of-the-Art NLP*

![Python](https://img.shields.io/badge/Python-3.11%2B-blue?style=for-the-badge&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-orange?style=for-the-badge&logo=pytorch)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-yellow?style=for-the-badge&logo=huggingface)

---

## 🚀 The Real-World Problem
In the modern healthcare ecosystem, medical professionals are drowning in data. Detailed patient encounters result in lengthy, unstructured voice-to-text transcriptions that are difficult to navigate. **Physician burnout is real**, and much of it stems from hours spent reviewing and organizing these verbose clinical notes instead of treating patients.

## 💡 The Solution
**Clinical AI Enhancer** is an intelligent NLP pipeline designed to reclaim that lost time. It doesn't just read text; it understands it. By combining advanced text augmentation, classification, and abstractive summarization, this tool converts raw medical "noise" into structured, high-value clinical insights.

It acts as a digital scribe that:
1.  **Cleans** raw transcription errors.
2.  **Classifies** cases into medical specialties (e.g., Cardiology, Neurology).
3.  **Summarizes** complex histories into concise reports.

---

## ✨ Key Features

### 1. Intelligent Preprocessing & Augmentation
- **Noise Reduction**: Automated pipelines using `NLTK` and RegEx to strip medical stop words and format raw dictations.
- **Data Balancing**: Utilizes `nlpaug` to synthetically augment underrepresented medical categories, ensuring the model learns robustly across all specialties.

### 2. High-Precision Classification (XLNet)
- Implements **XLNet**, a generalized autoregressive pretraining method, to accurately predict the **Medical Specialty** of a given transcription.
- Helps hospitals automatically route patient records to the correct department without manual intervention.

### 3. Abstractive Summarization (Pegasus & T5)
- **Pegasus (Google)**: Fine-tuned specifically for abstractive summarization, generating summaries that capture the "gist" of a patient's history without simply copying sentences.
- **T5 (Text-to-Text Transfer Transformer)**: employed to rewrite verbose notes into standardized, readable formats.

### 4. Rigorous Evaluation
- Validated using industry-standard metrics:
    - **ROUGE Scores**: To measure structural overlap with expert summaries.
    - **BERTScore**: To ensure the *semantic meaning* of the medical diagnosis is preserved, not just the keywords.

---

## 🛠️ Tech Stack

* **Core Framework**: Python, PyTorch
* **Models**: XLNet (Classification), Pegasus & T5 (Summarization)
* **Libraries**: Transformers (Hugging Face), Scikit-Learn, NLTK, Sumy, NLP Augmentation (nlpaug)
* **Data Handling**: Pandas, NumPy, Datasets

---

## 📊 Performance Highlights

The system was evaluated on the **MTSamples** dataset, achieving high fidelity in both classification and summarization tasks.

* **Semantic Integrity**: High BERTScore Precision indicates the model effectively captures clinical intent.
* **Robustness**: Successful handling of class imbalances via synonym replacement and context insertion augmentation.

---

## 🔧 Installation & Usage

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/yourusername/clinical-ai-enhancer.git](https://github.com/yourusername/clinical-ai-enhancer.git)
    cd clinical-ai-enhancer
    ```

2.  **Install Dependencies**
    ```bash
    pip install torch transformers datasets nlpaug rouge-score bert_score sumy
    ```

3.  **Run the Pipeline**
    * To train the classification model:
        ```bash
        python train_classifier.py --model xlnet
        ```
    * To generate summaries:
        ```bash
        python generate_summary.py --input "Patient presented with..."
        ```

---

## 🔮 Future Roadmap
* **Real-time API**: Deploying the model as a REST API for integration with Electronic Health Record (EHR) systems.
* **Speech-to-Text Integration**: Connecting directly to audio inputs for an end-to-end voice-to-summary solution.

---

*Built with ❤️ for better healthcare.*
