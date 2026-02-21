# 🌸 Iris Flower Prediction App  
**Streamlit • Scikit-learn • Docker**

A lightweight Machine Learning web application that predicts the **species of an Iris flower** based on user-provided measurements.  
The project demonstrates **end-to-end ML workflow** — from model training to UI development and containerized deployment.

---

## 🔍 Key Highlights

- End-to-end ML application (training → inference → UI)
- Interactive web interface using Streamlit
- Model persistence using Joblib
- Fully containerized with Docker
- Clean, minimal, and production-ready structure

---

## 🧠 Model Details

- **Dataset:** Iris Dataset (scikit-learn)
- **Algorithm:** Random Forest Classifier
- **Input Features:**
  - Sepal Length (cm)
  - Sepal Width (cm)
  - Petal Length (cm)
  - Petal Width (cm)
- **Output:** Predicted Iris species  
  *(Setosa, Versicolor, Virginica)*

---

## 🛠️ Tech Stack

- **Python 3.10**
- **Streamlit** – Frontend/UI
- **Scikit-learn** – Machine Learning
- **NumPy** – Numerical operations
- **Joblib** – Model serialization
- **Docker** – Containerization

---

## 📂 Project Structure

```text
iris-app/
│
├── app.py               # Streamlit UI and inference
├── model.py             # Model training script
├── iris_model.pkl       # Trained ML model
├── requirements.txt     # Python dependencies
├── Dockerfile           # Docker configuration
└── README.md            # Project documentation
```

---

## 🚀 How the Application Works

1. The model is trained on the Iris dataset using `model.py`.
2. The trained model is saved as a `.pkl` file.
3. The Streamlit app (`app.py`) loads the model.
4. Users provide flower measurements via sliders.
5. The model predicts and displays the flower species.
6. Docker packages the app for consistent deployment.

---

## ▶️ Run Locally (Without Docker)

```bash
pip install -r requirements.txt
python model.py
streamlit run app.py
```

Open in browser:  
**http://localhost:8501**

---

## 🐳 Run with Docker

```bash
docker build -t iris-streamlit .
docker run -p 8501:8501 iris-streamlit
```

Open in browser:  
**http://localhost:8501**

---

## 📊 Example Prediction

**Input:**
- Sepal Length: 5.1  
- Sepal Width: 3.5  
- Petal Length: 1.4  
- Petal Width: 0.2  

**Output:**  
✅ *Setosa*

---

## 📈 Future Improvements

- Display prediction probabilities
- Add model performance metrics
- Integrate FastAPI backend
- Deploy on cloud platforms (AWS / Azure)
- Add CI/CD pipeline

---

## 👨‍💻 Author

**Mohammad Kareem Khan**  
Junior AI / Machine Learning Engineer  

---

## 📄 License

This project is licensed under the **MIT License**.

---

⭐ If you found this project useful, feel free to star the repository!
