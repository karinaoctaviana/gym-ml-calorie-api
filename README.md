## 🧠 Model Architecture

This project uses a **Neural Network Regression Model** built with TensorFlow/Keras  
to predict calories burned during workout sessions.

### 🔬 Architecture Overview

```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense

model = Sequential([
    Dense(16, activation="relu", input_shape=(4,)),
    Dense(8, activation="relu"),
    Dense(1)
])
```
### ⚙️ Model Summary
```python
Model: "sequential"
_________________________________________________
 Layer (type)                Output Shape        Param #
=================================================
 dense (Dense)               (None, 16)         80
 dense_1 (Dense)             (None, 8)          136
 dense_2 (Dense)             (None, 1)          9
=================================================
Total params: 225
Trainable params: 225
Non-trainable params: 0
```
### 📊 Input Features
| Feature           | Description                                     |
| ----------------- | ----------------------------------------------- |
| ⚖️ weight         | Body weight (kg)                                |
| ⏱️ duration       | Workout duration (minutes)                      |
| 🏋️ exercise_type | Type of exercise (running, cycling, hiit, etc.) |
| 🔥 intensity      | Workout intensity (low, medium, high)           |
### 🎯 Output
| Target             |
| ------------------ |
| 🔥 calories burned |
## 🚀 Why Neural Network?

* Handles nonlinear relationships between workout variables
* Flexible architecture for scaling
* Easily extendable to mobile deployment (TFLite-ready)

  Built as part of my ML Engineering portfolio to demonstrate end-to-end workflow:
  data generation → preprocessing → model training → Dockerized API → CI/CD.
## 📦 Project Structure
```
gym-ml-api/
│
├── app/
│ └── main.py # FastAPI application
│
├── gym_calorie_model.h5 # Trained TensorFlow model
├── scaler.pkl # Feature scaler
│
├── Dockerfile # Container configuration
├── requirements.txt # Python dependencies
│
├── .github/
│ └── workflows/
│ └── ci.yml # GitHub Actions CI pipeline
│
└── README.md
```

### 🧩 Architecture Flow
User → FastAPI Endpoint → Load Model (.h5)
→ Apply Scaler
→ Predict Calories
→ Return JSON Response

This structure follows a **modular deployment-ready layout**, separating:
- API logic
- Model artifact
- Infrastructure config (Docker + CI)

---

# 🐳 Docker Setup

```markdown
🐳 Docker Setup

This API is fully containerized for reproducibility and deployment consistency.

🔨 Build Image
```bash
docker build -t gym-ml-api .

▶️ Run Container
```bash
docker run -p 8000:8000 gym-ml-api
```
# 🌐 Access API
Swagger UI:
http://localhost:8000/docs
## 💡 Why Docker?
* Ensures environment consistency
* Avoids local dependency conflicts (protobuf trauma 👀)
* Ready for cloud deployment (Render / Railway / VPS)

---

# 🔄 CI/CD Pipeline

```markdown
## 🔄 CI/CD (GitHub Actions)

This project uses GitHub Actions to automatically validate the API on every push.

### ⚙️ CI Workflow

File:
.github/workflows/ci.yml

Pipeline Steps:
- Checkout repository
- Setup Python 3.10
- Install dependencies
- Validate FastAPI import

```yaml
name: Gym ML API CI

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v4

    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: "3.10"

    - name: Install dependencies
      run: |
        pip install -r requirements.txt

    - name: Test app import
      run: |
        python -c "from app.main import app"
```
## 🚀 Why CI?
* Prevents broken pushes
* Ensures production-ready structure
* Demonstrates real ML engineering workflow

---

# 📈 Future Improvements (Mid-Level Engineer Mode ON)

```markdown
## 📈 Future Improvements

- Add unit testing with Pytest
- Add model performance logging
- Convert model to TensorFlow Lite for mobile deployment
- Add monitoring (Prometheus / Grafana)
- Deploy to cloud (Render / Railway / GCP)
```
# 💫 Personal Touch
### 💫 About This Project

Built as part of my journey as an aspiring ML Engineer.

This project represents:
- My transition from model training → real API deployment
- Handling real-world dependency conflicts (hello protobuf 👋)
- Learning Docker & CI/CD the practical way

Because machine learning isn't just about training models.
It's about shipping them.
