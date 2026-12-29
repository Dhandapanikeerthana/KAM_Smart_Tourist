
# 🌍 Smart Tourist Safety Monitoring & Incident Response System

> An AI-powered tourist safety monitoring system using GPS Tracking, Geo-Fencing, Machine Learning and Real-Time Emergency Response.

![Python](https://img.shields.io/badge/Python-Backend-blue)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![SQLite](https://img.shields.io/badge/Database-SQLite-blue)
![AI](https://img.shields.io/badge/AI-Machine%20Learning-orange)
![Project](https://img.shields.io/badge/Project-Mini%20Project-purple)


## 📖 Project Overview

The Smart Tourist Safety Monitoring & Incident Response System is an AI-powered application designed to improve tourist safety through GPS tracking, Geo-Fencing, intelligent risk prediction and emergency response management.

The system monitors tourist locations, identifies potentially dangerous zones, predicts safety risks and generates real-time alerts for tourists and authorized personnel.

The project combines Artificial Intelligence, Geographic Information Systems (GIS) and Location-Based Services (LBS) to support proactive tourist safety monitoring.

---

## ❗ Problem Statement

Tourists visiting unfamiliar destinations may unknowingly enter restricted or dangerous geographical areas.

Traditional safety systems mainly depend on manual emergency reporting, which may delay emergency assistance.

### Major Challenges

- 📍 Lack of real-time tourist monitoring.
- ⚠️ Unawareness of dangerous locations.
- 🚨 Delayed emergency response.
- 🛣️ Unexpected route deviation.
- 💤 Unnoticed tourist inactivity.
- 📉 Lack of intelligent risk analysis.

---

## 🎯 Project Objectives

- Improve tourist safety through continuous GPS monitoring.
- Identify restricted and high-risk geographical zones.
- Predict potential safety risks using Machine Learning.
- Generate real-time safety alerts.
- Provide emergency SOS functionality.
- Support authorities in monitoring and managing incidents.
- Reduce emergency response delays.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 User Authentication | Secure login and registration |
| 📍 GPS Tracking | Real-time location monitoring |
| 🗺️ Geo-Fencing | Virtual geographical boundaries |
| 🤖 AI Risk Prediction | Intelligent safety risk analysis |
| 📊 Safety Score | Tourist safety score out of 100 |
| 🛣️ Route Monitoring | Planned route tracking |
| ⚠️ Anomaly Detection | Unusual movement detection |
| 🚨 Emergency SOS | Emergency incident reporting |
| 🖥️ Authority Dashboard | Centralized monitoring |
| 🏥 Emergency Services | Nearby assistance locations |
| ⚡ WebSocket | Real-time communication |
| 📱 Android Integration | Mobile application support |

---

## 🛠️ Technology Stack

### 🎨 Frontend

- React.js
- Vite
- HTML
- CSS
- JavaScript
- Leaflet
- OpenStreetMap

### ⚙️ Backend

- Python
- FastAPI
- REST APIs
- WebSocket

### 🗄️ Database

- SQLite
- SQLAlchemy

### 🤖 Artificial Intelligence

- Machine Learning
- Logistic Regression
- NumPy
- Risk Prediction

### 🗺️ Geographic Technologies

- GPS
- Geo-Fencing
- Haversine Formula
- Ray Casting Algorithm
- Geographic Information System (GIS)

### 🔐 Security

- JWT Authentication
- bcrypt Password Hashing
- Role-Based Access Control

### 📱 Mobile Development

- Capacitor
- Android Studio

### 🧰 Development Tools

- Visual Studio Code
- Git
- GitHub

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Tourist Application] --> C[React Frontend]
    B[Authority Dashboard] --> C
    C --> D[FastAPI Backend]
    D --> E[GPS Monitoring]
    D --> F[Geo-Fencing Engine]
    D --> G[AI Risk Prediction]
    D --> H[Anomaly Detection]
    E --> I[SQLite Database]
    F --> I
    G --> I
    H --> I
    I --> J[Alerts and SOS Management]
    J --> B
```

### Architecture Components

- 📱 Tourist Application
- 🖥️ Authority Control Room
- 🎨 Frontend Layer
- ⚙️ Backend Layer
- 🤖 AI Risk Prediction Engine
- 🗺️ Geo-Fencing Engine
- 🗄️ Database Layer
- 🔐 Security Layer

---

## 🧩 System Modules

### 1. 🔐 Authentication Module

- User registration and login.
- JWT-based authentication.
- Password hashing using bcrypt.
- Role-based access control.

### 2. 📍 GPS Tracking Module

- Collects latitude and longitude.
- Monitors tourist movement.
- Maintains location history.
- Displays current location on the map.

### 3. 🗺️ Geo-Fencing Module

- Creates virtual geographical boundaries.
- Supports circular and polygon zones.
- Detects zone entry and exit.
- Generates warnings for restricted areas.

### 4. 🤖 AI Risk Prediction Module

- Uses Logistic Regression.
- Processes seven safety-related features.
- Predicts risk probability.
- Calculates safety scores.
- Classifies risk into four categories.

### 5. ⚠️ Anomaly Detection Module

- Detects unusual inactivity.
- Identifies abnormal movement speed.
- Detects route deviations.
- Identifies unusual movement patterns.

### 6. 🚨 Emergency SOS Module

- Provides one-press emergency assistance.
- Shares available tourist location.
- Creates emergency incident records.
- Notifies the authority dashboard.
- Tracks incident resolution status.

### 7. 🏥 Location-Based Services Module

- Identifies nearby hospitals.
- Locates police stations.
- Displays fire stations.
- Identifies help centres.

### 8. 🖥️ Authority Control Room Module

- Monitors tourist locations.
- Displays real-time risk alerts.
- Manages geographical safety zones.
- Handles emergency SOS incidents.
- Updates incident status.

---

## 🧠 Algorithms Used

### 1. 🤖 Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used to predict the probability of a potential safety risk.

#### Input Features

1. 📍 Geographical Zone Risk
2. 🌙 Night-Time Condition
3. 🌳 Location Isolation
4. 🚗 Speed Anomaly
5. ⏳ Tourist Inactivity
6. 🛣️ Route Deviation
7. 🔋 Battery Level

The model is trained using 6,000 synthetic data samples.

### 2. 📐 Haversine Formula

The Haversine formula calculates the geographical distance between two GPS coordinates.

It determines whether a tourist is inside or outside a circular Geo-Fence.

### 3. 📏 Ray Casting Algorithm

The Ray Casting algorithm determines whether a tourist's location lies inside or outside a polygon-shaped geographical boundary.

- Odd number of intersections: Inside the polygon.
- Even number of intersections: Outside the polygon.

---

## 📊 Risk Classification

| Risk Probability | Risk Level |
|---|---|
| Below 0.28 | 🟢 Safe |
| 0.28 to below 0.50 | 🟡 Caution |
| 0.50 to below 0.75 | 🟠 High |
| 0.75 and above | 🔴 Critical |

### 🧮 Safety Score Calculation

**Safety Score = (1 - Risk Probability) × 100**

#### Example

- Risk Probability: 0.86
- Safety Score: 14/100
- Risk Level: 🔴 Critical

---

## 🔄 System Workflow

1. 🔐 Tourist registers and logs into the application.
2. 📍 GPS collects the current location.
3. ⚙️ Location information is sent to the backend.
4. 🗺️ Geo-Fencing checks geographical boundaries.
5. 🧠 Risk-related features are extracted.
6. 🤖 AI model predicts the risk probability.
7. 📊 The system calculates the safety score.
8. 📱 Risk level is displayed to the tourist.
9. ⚠️ Alerts are generated when necessary.
10. 🖥️ Authority dashboard receives real-time updates.
11. 🚨 Emergency SOS incidents are managed by authorities.

---

## 📱 Tourist Application

Tourists can:

- 🔐 Register and log in.
- 📍 View their current GPS location.
- 📊 Monitor their safety score.
- ⚠️ Receive Geo-Fence alerts.
- 🛣️ Plan and monitor travel routes.
- 🚧 Receive route deviation warnings.
- 🚨 Activate emergency SOS.
- 📋 Check emergency incident status.
- 🏥 Find nearby emergency services.

---

## 🖥️ Authority Dashboard

Authorized personnel can:

- 📍 Monitor tourist locations.
- 📊 View tourist safety scores.
- 🔔 Receive risk notifications.
- 🗺️ Manage Geo-Fenced zones.
- 🚨 Monitor active SOS incidents.
- ✅ Acknowledge emergency requests.
- 🚑 Coordinate emergency assistance.
- 📋 Update incident status.

### 🚨 Emergency Incident Lifecycle

1. 🔴 **Open** – Emergency SOS received.
2. 🟡 **Acknowledged** – Authority accepts the alert.
3. 🔵 **Dispatched** – Assistance is arranged.
4. 🟢 **Resolved** – Emergency incident is closed.

---

## 🔐 Security Features

- JWT-Based Authentication
- bcrypt Password Hashing
- Role-Based Access Control
- Protected API Endpoints
- User Credential Validation

---

## 💻 Hardware Requirements

| Hardware | Requirement |
|---|---|
| 💻 Processor | Intel Core i3 or above |
| 🧠 RAM | 8 GB recommended |
| 📱 Smartphone | Android device |
| 📍 GPS | Location services enabled |
| 🌐 Internet | Active internet connection |
| 💾 Storage | Sufficient project storage |

---

## ⚙️ Software Requirements

- Python
- Node.js
- FastAPI
- React.js
- SQLite
- Vite
- Android Studio
- Capacitor
- Visual Studio Code
- Git

---

## 🧪 Testing

The system is designed to test the following functionalities:

- User Registration
- User Login
- GPS Location Tracking
- AI Risk Prediction
- Geo-Fence Detection
- Emergency SOS
- Route Deviation Detection
- Authority Dashboard Updates
- Incident Status Management

---

## ⚠️ Project Limitations

- AI model currently uses synthetic training data.
- Verified real-world incident datasets are limited.
- GPS accuracy depends on satellite signal availability.
- Live communication requires internet connectivity.
- Continuous GPS tracking may increase battery consumption.
- Official hazard maps are not integrated for all tourist destinations.

---

## 🚀 Future Enhancements

- 🌍 Integration with real-world tourist incident datasets.
- 🗺️ Integration with official government hazard maps.
- 🤖 Improved AI risk prediction accuracy.
- 📡 Offline emergency communication.
- 🚑 Integration with emergency response services.
- 🗣️ Multilingual tourist support.
- ⌚ Wearable device integration.
- 🔋 Battery optimization.

---

## 🏁 Conclusion

The Smart Tourist Safety Monitoring & Incident Response System demonstrates how Artificial Intelligence, GPS tracking, Geo-Fencing and real-time communication can be combined to support proactive tourist safety monitoring and emergency incident management.

The system aims to improve tourist awareness, identify potential risks and assist authorities in responding to emergency situations more efficiently.

---

## 🎓 Academic Project

- **Project Type:** Mini Project
- **Department:** Computer Science and Engineering
- **Project Review:** Review 2
- **Domain:** Artificial Intelligence, Machine Learning, GIS and Public Safety

---

## 👩‍💻 Contributors

-  Team Member Names: Keerthana D, Maha Shree M, Atchaya B
-  Register Numbers : 212224040155, 212224110035, 212224220015


## 📚 References

- Python Documentation
- FastAPI Documentation
- React Documentation
- SQLite Documentation
- OpenStreetMap
- Leaflet Documentation
- Logistic Regression
- Haversine Formula
- Ray Casting Algorithm

---

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
</p>
