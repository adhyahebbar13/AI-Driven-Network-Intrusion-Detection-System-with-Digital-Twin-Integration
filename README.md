# AI-Driven Network Intrusion Detection System with Digital Twin Integration

## Overview

This project implements a machine learning-based Network Intrusion Detection System (NIDS) using the CICIDS2017 dataset. It focuses on detecting malicious network activities such as DDoS attacks through robust data preprocessing, feature engineering, and classification models. The system is designed as a scalable pipeline and explores integration with a digital twin for real-time monitoring and adaptive threat response.

---

## Key Features

* End-to-end data preprocessing (handling nulls, infinities, duplicates)
* Feature engineering and selection for high-impact network attributes
* Protocol-level traffic analysis (SYN flags, flow rates, etc.)
* Machine learning-based attack detection using XGBoost
* Scalable and modular pipeline design
* Conceptual integration with a digital twin for real-time network simulation

---

## Tech Stack

* **Programming:** Python
* **Data Processing:** Pandas, NumPy
* **Machine Learning:** Scikit-learn, XGBoost
* **Visualization:** Matplotlib, Seaborn
* **Dashboard (optional):** Streamlit

---

## Dataset

* **CICIDS2017**
  A comprehensive dataset containing real-world network traffic with labeled benign and malicious flows.

---


## Workflow

1. **Data Collection & Loading**
   Load and combine CICIDS2017 CSV files into a unified dataset

2. **Data Preprocessing**

   * Handle missing and infinite values
   * Remove duplicates
   * Normalize and clean features

3. **Feature Engineering**

   * Extract protocol-level insights
   * Select important features for modeling

4. **Model Development**

   * Train classification models (XGBoost)
   * Evaluate using accuracy, precision, recall, F1-score

5. **Analysis & Visualization**

   * Explore attack patterns
   * Visualize feature importance and predictions

6. **Digital Twin Integration (Concept)**

   * Simulate network behavior
   * Enable real-time anomaly detection and response

---

## Results

* Effective detection of network attacks such as DDoS
* Improved model robustness through feature engineering and preprocessing
* Scalable pipeline suitable for real-time extensions

*(Add your actual metrics here for stronger impact)*

---

## Future Improvements

* Real-time deployment using streaming data
* Integration with SIEM tools
* Advanced deep learning models (LSTM, Autoencoders)
* Full implementation of digital twin-based monitoring system

---

## How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/nids-project.git

# Navigate to project
cd nids-project


# Run notebook / training script
jupyter notebook
```

---

## Author

Adhya Hebbar

---

## License

This project is open-source and available under the MIT License.
