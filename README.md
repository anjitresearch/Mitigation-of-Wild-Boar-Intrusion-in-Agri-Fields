🐗 AI-Based Real-Time Wild Boar Intrusion Mitigation System
Thoothukudi District | Tamirabarani Basin

Hackathon Project – Pearl City Innovation Challenge 2026

📌 Project Overview

Wild boar intrusion is causing significant crop damage in agricultural regions of Thoothukudi district. Farmers face recurring economic losses due to night-time wildlife movement near forest edges and dry river basins.

This project presents a real-time AI-powered monitoring and mitigation system that combines:

🧠 AI-based animal detection

🌍 Geo-mapping dashboard

📊 Risk analytics & forecasting

📱 Farmer alert system

📡 IoT-based intrusion tracking

The goal is to provide a scalable district-level solution for DRDA and local administration.

🎯 Problem Statement

How can we design a real-time, technology-enabled system that reduces wild boar intrusion in agricultural fields by integrating environmental data, AI detection, and geo-spatial risk mapping?

🚀 Key Features
🔴 Real-Time Intrusion Detection

AI-based wild boar detection (YOLO-ready structure)

IoT simulation for live intrusion updates

GPS-based village tagging

🌍 Live Geo Mapping

Interactive Leaflet map

Heatmap visualization

Risk-level color coding:

🔴 High (>75%)

🟠 Medium (50–75%)

🟢 Low (<50%)

📊 Analytics Dashboard

Total alerts today

High-risk villages

Weekly intrusion trends

Risk distribution charts

14-day forecast

10-year projection model (2026–2036)

📱 Alert System

SMS-ready structure (Twilio integration)

Farmer notifications

DRDA control dashboard

☁️ Cloud-Ready Architecture

Flask REST API backend

SQLite (Development) / PostgreSQL (Production)

Modular structure for scaling

🏗 System Architecture
IoT Camera / AI Detection
        ↓
Edge Device Processing
        ↓
Flask Backend API
        ↓
Database (SQLite / PostgreSQL)
        ↓
Dashboard + Map (Leaflet + Chart.js)
        ↓
SMS Alerts + Analytics Engine

📂 Project Structure
wild-boar-mitigation/
│
├── main.py
├── requirements.txt
├── database.db
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── dashboard.js
│
└── README.md

🛠 Technology Stack
Layer	Technology
Backend	Flask (Python)
Database	SQLite
Frontend	HTML, CSS, JS
Mapping	Leaflet.js + OpenStreetMap
Charts	Chart.js
AI Ready	YOLO (structure included)
Deployment	Replit / Render / AWS
⚙️ Installation Guide
1️⃣ Clone Repository
git clone [https://github.com/yourusername](https://github.com/anjitresearch/Mitigation-of-Wild-Boar-Intrusion-in-Agri-Fields.git
cd wild-boar-mitigation

2️⃣ Create Virtual Environment
python -m venv venv
source venv/bin/activate  (Linux/Mac)
venv\Scripts\activate     (Windows)

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Run Application
python main.py


Open browser:

http://localhost:5000

🔌 API Endpoints
GET /data

Returns latest intrusion records.

POST /add_intrusion

Adds new intrusion (for IoT integration).

GET /forecast

Returns risk prediction data.

GET /analytics

Returns dashboard statistics.

🧠 Risk Calculation Logic

Risk Score Formula:

Risk = (Rainfall Factor × 0.3)
      + (Crop Stage × 0.3)
      + (Forest Proximity × 0.2)
      + (Historical Intrusion × 0.2)


Forecast Engine:

14-Day Risk Prediction

10-Year Trend Model

📈 Cost Overview
Pilot (10 Villages)

₹45.8 Lakhs (Year 1)

Full District (50 Villages)

₹1.5 – ₹1.75 Crores (Year 1)

Expected ROI:
System pays for itself within 1–2 agricultural seasons.

📊 Future Enhancements

Drone-based surveillance

Satellite vegetation mapping

Farmer mobile app (Flutter)

Machine learning intrusion prediction

Government scheme integration

Role-based login (Admin / Officer / Farmer)

🏛 Government Implementation Potential

This system can support:

DRDA Monitoring

Agriculture Department

Forest Department

Revenue & Disaster Management

Climate Resilience Planning

🔐 Environment Variables (For Production)
TWILIO_SID=your_sid
TWILIO_AUTH=your_token
WEATHER_API_KEY=your_api_key
SECRET_KEY=your_secret

📜 License

ANJIT SCHOOL OF AI License

👤 Developed For

Thoothukudi Hackathon 2026
Pearl City Innovation Challenge
StartupTN + District Administration

🏆 Impact Statement

With district-level deployment, the system can reduce annual crop losses worth ₹5–7 Crores and provide data-driven wildlife management for sustainable agriculture.
