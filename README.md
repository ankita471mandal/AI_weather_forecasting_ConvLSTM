# 🌦️ AI Weather Forecasting using ConvLSTM
## 📌 Project Overview

This project uses **ConvLSTM (Convolutional Long Short-Term Memory)** networks to forecast multiple weather variables by learning both spatial and temporal patterns from historical weather observations.

Three separate deep learning models were trained to predict:

- 🌧️ Rainfall
- 🌡️ Maximum Temperature
- ❄️ Minimum Temperature

The models were trained, evaluated, and compared against a persistence baseline.

---

## ✨ Features

- Weather forecasting using ConvLSTM
- Multi-variable prediction
- Data preprocessing and normalization
- Time-series sequence generation
- Separate models for each weather variable
- EarlyStopping and ModelCheckpoint
- Model evaluation using MAE
- Actual vs Predicted visualization

---

## 🧠 Model Architecture

```
Historical Weather Data
          │
          ▼
 Data Preprocessing
          │
          ▼
   Normalization
          │
          ▼
Sequence Generation
          │
          ▼
    ConvLSTM Model
          │
          ▼
 Weather Prediction
          │
          ▼
 Model Evaluation
          │
          ▼
 Visualization
```

---

## 🛠️ Tech Stack

- Python
- TensorFlow
- Keras
- ConvLSTM2D
- NumPy
- Matplotlib
- Google Colab

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/ankita471mandal/AI-Weather-Forecasting-ConvLSTM.git
```

Go to the project folder:

```bash
cd AI-Weather-Forecasting-ConvLSTM
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

1. Open the Jupyter Notebook.

```
Weather_Forecasting_ConvLSTM.ipynb
```

2. Install the required libraries.

3. Load the dataset.

4. Run the notebook cells sequentially.

---

## 📊 Results

The ConvLSTM models successfully learned spatio-temporal weather patterns and generated predictions for:

- Rainfall
- Maximum Temperature
- Minimum Temperature

Example prediction:

<p align="center">
<img src="images/actual_vs_predicted_3vars_corrected.png" width="800">
</p>

---

## 📈 Evaluation

Performance was evaluated using:

- Mean Absolute Error (MAE)
- Comparison with Persistence Baseline

---

## 👩‍💻 My Contribution

As the Machine Learning Developer in this project, my responsibilities included:

- Data preprocessing
- Data normalization
- Sequence generation
- ConvLSTM model development
- Model training
- Model evaluation
- Prediction generation
- Visualization of results

---

## 🔮 Future Improvements

- Streamlit web application
- Real-time weather forecasting
- Support for additional weather variables
- Interactive dashboard
- Hyperparameter optimization

---

## 📜 License

This project is licensed under the MIT License.

---

## 🙋 Author

**Ankita Mandal**

B.Tech Computer Science & Engineering

Machine Learning | Deep Learning | AI Enthusiast
