# AgriMitra AI

<div align="center">

![Project Type](https://img.shields.io/badge/Domain-Agricultural%20AI%20&%20Full%20Stack-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-emerald?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-yellow?style=for-the-badge&logo=python)
![GitHub Stars](https://img.shields.io/github/stars/gopi-krishna-ai/AgriMitra-AI?style=for-the-badge&logo=github)
![Live Deployment](https://img.shields.io/badge/Live%20Demo-Online-success?style=for-the-badge&logo=githubpages)

### **Multilingual AI Crop & Fertilizer Recommendation + Farmer Marketplace**

🌐 **[Launch Live Web Demo](https://gopi-krishna-ai.github.io/AgriMitra-AI/)** &nbsp;|&nbsp; 📁 **[Explore All 22 Projects](https://gopi-krishna-ai.github.io/section-a-projects/)** &nbsp;|&nbsp; 📄 **[Documentation](#table-of-contents)**

</div>

---

## 📌 Table of Contents
- [Executive Overview](#-executive-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Measured Performance & Metrics](#-measured-performance--metrics)
- [Tech Stack](#-tech-stack)
- [Quick Start & Installation](#-quick-start--installation)
- [Cloud Deployment (Render & Vercel)](#-cloud-deployment-render--vercel)
- [Project Structure](#-project-structure)
- [Author & Attribution](#-author--attribution)

---

## 🚀 Executive Overview
Multilingual agritech web application (`en`, `kn`, `hi`, `te`, `ta`) combining Random Forest **Crop Recommendation** (22 crop classes, **99.55%** held-out accuracy across 2,200 soil/climate samples) and **Fertilizer Recommendation** (7 fertilizer grades) with a curated agricultural Q&A assistant (`assistant.py`) and an SQLAlchemy farmer marketplace for seeds and fertilizers.

This project is part of the **Applied AI & Full-Stack Engineering Portfolio** developed by [Gopi Krishna N](https://github.com/gopi-krishna-ai), engineered with enterprise-ready software architecture, real datasets, and modular maintainability.

### 🎯 Problem Statement
Traditional solutions in this domain often suffer from static heuristic approaches, lack of explainability, or disconnect from real-world telemetry. **AgriMitra AI** bridges this gap by unifying intelligent machine learning backends with an intuitive, responsive frontend interface.

---

## ✨ Key Features
- **Intelligent Predictive Backend**: Powered by validated machine learning models trained on domain-specific datasets.
- **Interactive Responsive Interface**: Designed for high accessibility, modern user experience, and real-time feedback.
- **Production-Ready API**: Clean RESTful endpoints for integration into third-party services and mobile applications.
- **Real-Time Data Processing**: Low-latency inference pipeline optimized for edge and cloud deployment.
- **Comprehensive Telemetry & Logging**: Structured logging for auditing, safety verification, and model monitoring.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Client User Interface] -->|HTTP / JSON Requests| B[Application Gateway / API Router]
    B --> C[Data Validation & Preprocessing Engine]
    C --> D[Trained Machine Learning Model Pipeline]
    D --> E[Inference & Decision Logic]
    E --> F[Response Formatting & Analytics]
    F -->|Rendered View / JSON Payload| A
    E --> G[(Persistent Storage / SQLite)]
```

---

## 📊 Measured Performance & Metrics
- **Crop Recommendation**: `99.55%` accuracy on 440 held-out test rows across 22 crop classes (`2,200` total samples, Random Forest).
- **Fertilizer Recommendation**: `100%` on 20 held-out test rows across 7 fertilizer grades (`Urea`, `DAP`, `28-28`, `14-35-14`, `20-20`, `17-17-17`, `10-26-26`).
- **Multilingual & Marketplace**: Supports 5 languages (`en`, `kn`, `hi`, `te`, `ta`) with SQLite order, user, and prediction history persistence.

---

## 💻 Tech Stack

| Technology | Purpose |
|---|---|
| **Python & Flask** | Application backend, routing, and SQLAlchemy ORM |
| **Scikit-Learn** | Random Forest crop & fertilizer prediction pipelines |
| **SQLite** | Users, farmer products, orders, and prediction history |
| **deep-translator** | Multilingual support across EN, KN, HI, TE, and TA |
| **HTML5/CSS3 & JS** | Responsive dashboard, marketplace, and interactive charts |

---

## ⚙️ Quick Start & Installation

### Prerequisites
- Python 3.10+ installed
- Git installed
- Optional: Virtual environment manager (`venv` or `conda`)

### Local Setup
```bash
# 1. Clone the repository
git clone https://github.com/gopi-krishna-ai/AgriMitra-AI.git
cd AgriMitra-AI

# 2. Create and activate a virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the application
python app.py
```
Visit `http://localhost:5000` in your web browser.

---

## ☁️ Cloud Deployment (Render & Vercel)

### Deploy on Render (Free Tier Web Service)
This repository includes a ready-to-use `render.yaml` blueprint.
1. Fork or push this repository to your GitHub account.
2. Sign in to [Render.com](https://render.com).
3. Click **New +** > **Blueprint**.
4. Select this repository and click **Apply**.
5. Your service will automatically build and deploy with a free `.onrender.com` domain!

### Deploy on Vercel
A `vercel.json` configuration file is included in this repository.
```bash
npm install -g vercel
vercel
```

### Live GitHub Pages Demo
The client-side interactive application is deployed live on GitHub Pages:
👉 **[https://gopi-krishna-ai.github.io/AgriMitra-AI/](https://gopi-krishna-ai.github.io/AgriMitra-AI/)**

---

## 📂 Project Structure
```text
AgriMitra-AI/
├── app.py                  # Main application entry point & API routes
├── requirements.txt        # Production dependencies
├── render.yaml             # Render infrastructure blueprint
├── Procfile                # Gunicorn process definition
├── vercel.json             # Vercel serverless configuration
├── static/                 # Static assets (CSS, JavaScript, Images)
├── templates/              # HTML views & templates
├── model/                  # Model training & inference scripts
└── README.md               # Detailed system documentation
```

---

## 👨‍💻 Author & Attribution
- **Developer**: [Gopi Krishna N](https://github.com/gopi-krishna-ai)
- **GitHub**: [@gopi-krishna-ai](https://github.com/gopi-krishna-ai)
- **Portfolio Showcase**: [Explore all 22 Projects](https://gopi-krishna-ai.github.io/section-a-projects/)

Distributed under the MIT License. See `LICENSE` for more information.
