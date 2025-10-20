# Thoracic Disease Diagnosis 🩺

Thoracic Disease Diagnosis (TDD) is a Django-based web application that uses deep learning models to analyze chest X-ray images and predict possible thoracic diseases.  

This project is developed as part of a Final Year Project (FYP) to demonstrate the integration of AI in medical imaging.

---

## 🚀 Features
- User authentication (Sign Up / Login)  
- Upload chest X-ray images for diagnosis  
- AI model prediction (using DenseNet121 / CNN)  
- PDF report generation for results  
- Dashboard for patient history and diagnosis tracking  
- Admin panel for managing users & data  

---

## ⚙️ Requirements

Before starting, make sure you have installed:
- [Python 3.10+](https://www.python.org/downloads/)  
- [Git](https://git-scm.com/)  

---

## 📥 Installation & Setup

```bash
# 1️⃣ Clone the Repository
git clone https://github.com/ahmedkhan58555/Thoracic-Disease-Diagnosis.git
cd Thoracic-Disease-Diagnosis

# 2️⃣ Create Virtual Environment & Activate
# Windows
python -m venv venv
venv\Scripts\activate

# Linux / Mac
python3 -m venv venv
source venv/bin/activate

# 3️⃣ Install Dependencies
pip install -r requirements.txt

#commands for database migrations
python manage.py makemigrations
python manage.py migrate

# 4️⃣ Run Development Server
python manage.py runserver


### Now open in your browser:
👉 http://127.0.0.1:8000
```
## 📂 Project Structure
```bash
Thoracic-Disease-Diagnosis/
│
├── manage.py
├── requirements.txt
├── README.md
├── db.sqlite3                # database 
├── venv/                     # virtual environment 
├── static/                   # CSS, JS, images
├── media/uploads/            # uploaded X-rays & reports
├── app_name/                 # Django app (models, views, urls)
└── templates/                # HTML templates

