
# Smart Tourist Safety Monitoring & Incident Response System

## Project Overview

The Smart Tourist Safety Monitoring & Incident Response System is an AI-powered application designed to improve tourist safety through GPS tracking, Geo-Fencing, intelligent risk prediction, and emergency response management.

The system continuously monitors tourist locations, identifies potentially dangerous zones, predicts safety risks, and generates real-time alerts for tourists and authorized personnel.

## Problem Statement

Tourists visiting unfamiliar locations may unknowingly enter restricted or dangerous areas. Traditional safety systems often depend on manual emergency reporting, which can delay assistance.

This project addresses these challenges through automated location monitoring, AI-based risk analysis, Geo-Fencing, and emergency SOS management.

## Project Objectives

- Improve tourist safety through continuous GPS monitoring.
- Identify restricted and high-risk geographical zones.
- Predict potential safety risks using Machine Learning.
- Generate real-time safety alerts.
- Provide emergency SOS functionality.
- Support authorities in monitoring and managing incidents.
- Reduce emergency response delays.

## Key Features

- User Registration and Authentication
- Role-Based Access Control
- Live GPS Location Tracking
- Circular and Polygon Geo-Fencing
- AI-Based Risk Prediction
- Tourist Safety Score
- Route Planning and Monitoring
- Route Deviation Detection
- Abnormal Movement Detection
- Emergency SOS Alert
- Authority Control Room Dashboard
- Emergency Incident Management
- Nearby Emergency Services
- Real-Time WebSocket Communication
- Android Application Integration
- Simulated Location Testing

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend Development |
| FastAPI | REST API Development |
| React.js | Frontend Development |
| Vite | Frontend Build Tool |
| SQLite | Database Management |
| SQLAlchemy | Database Interaction |
| NumPy | Numerical Computation |
| Logistic Regression | AI Risk Prediction |
| Leaflet | Interactive Maps |
| OpenStreetMap | Geographical Map Data |
| WebSocket | Real-Time Communication |
| JWT | User Authentication |
| bcrypt | Password Hashing |
| Capacitor | Android Integration |
| Android Studio | Android Application Build |
| VS Code | Code Development |

## System Architecture

Tourist Application / Authority Dashboard
            |
            v
     React + Vite Frontend
            |
            v
      Python FastAPI Backend
            |
            v
      Monitoring Pipeline
            |
            +----------------------+
            |                      |
            v                      v
      Geo-Fencing Engine     AI Risk Engine
            |                      |
            +----------+-----------+
                       |
                       v
               SQLite Database
                       |
                       v
             Alerts and SOS Updates

## System Modules

### 1. Authentication Module

- Tourist and authority registration.
- Secure login using JWT.
- Password hashing using bcrypt.
- Role-based access control.

### 2. GPS Tracking Module

- Collects latitude and longitude.
- Monitors tourist movement.
- Maintains location history.
- Displays current location on the map.

### 3. Geo-Fencing Module

- Creates virtual geographical boundaries.
- Supports circular and polygon zones.
- Detects zone entry and exit.
- Generates warnings for restricted areas.

### 4. AI Risk Prediction Module

- Uses Logistic Regression.
- Processes seven safety-related features.
- Predicts risk probability.
- Calculates the safety score.
- Classifies risk into four categories.

### 5. Anomaly Detection Module

- Detects unusual inactivity.
- Identifies abnormal movement speed.
- Detects route deviations.
- Identifies unusual movement patterns.

### 6. Emergency SOS Module

- Provides one-press emergency assistance.
- Shares available tourist location.
- Creates emergency incident records.
- Notifies the authority dashboard.
- Tracks incident resolution status.

### 7. Location-Based Services Module

- Identifies nearby hospitals.
- Locates police stations.
- Displays fire stations and help centres.
- Supports emergency assistance.

### 8. Authority Control Room

- Monitors tourist locations.
- Displays real-time risk alerts.
- Manages geographical safety zones.
- Handles emergency SOS incidents.
- Updates incident status.

## Algorithms Used

### 1. Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used to predict the probability of a potential safety risk.

The model uses seven input features:

1. Geographical Zone Risk
2. Night-Time Condition
3. Location Isolation
4. Speed Anomaly
5. Tourist Inactivity
6. Route Deviation
7. Battery Level

The model is trained using 6,000 synthetic data samples.

### 2. Haversine Formula

The Haversine formula calculates the geographical distance between two GPS coordinates.

It is used to determine whether a tourist is inside or outside a circular Geo-Fence.

### 3. Ray Casting Algorithm

The Ray Casting algorithm determines whether a tourist's location lies inside or outside a polygon-shaped geographical boundary.

- Odd number of intersections: Inside the polygon.
- Even number of intersections: Outside the polygon.

## Risk Classification

| Risk Probability | Risk Level |
|---|---|
| Below 0.28 | Safe |
| 0.28 to below 0.50 | Caution |
| 0.50 to below 0.75 | High |
| 0.75 and above | Critical |

## Safety Score Calculation

Safety Score = (1 - Risk Probability) × 100

Example:

- Risk Probability: 0.86
- Safety Score: 14/100
- Risk Level: Critical

## Emergency Incident Lifecycle

1. Open – Emergency SOS received.
2. Acknowledged – Authority accepts the alert.
3. Dispatched – Assistance is arranged.
4. Resolved – Emergency incident is closed.

## System Workflow

1. Tourist registers and logs into the application.
2. GPS collects the current location.
3. Location information is sent to the backend.
4. Geo-Fencing checks geographical boundaries.
5. Risk-related features are extracted.
6. AI model predicts the risk probability.
7. The system calculates the safety score.
8. Risk level is displayed to the tourist.
9. Alerts are generated when necessary.
10. Authority dashboard receives real-time updates.
11. Emergency SOS incidents are managed by authorities.

## Tourist Application

Tourists can:

- Register and log in.
- View their current GPS location.
- Monitor their safety score.
- Receive Geo-Fence alerts.
- Plan and monitor travel routes.
- Receive route deviation warnings.
- Activate emergency SOS.
- Check emergency incident status.
- Find nearby emergency services.

## Authority Dashboard

Authorized personnel can:

- Monitor tourist locations.
- View tourist safety scores.
- Receive risk notifications.
- Manage Geo-Fenced zones.
- Monitor active SOS incidents.
- Acknowledge emergency requests.
- Coordinate emergency assistance.
- Update incident status.

## Hardware Requirements

- Laptop or Desktop
- Intel Core i3 or Above
- 8 GB RAM Recommended
- Android Smartphone
- GPS Location Services
- Internet Connection

## Software Requirements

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

## Security Features

- JWT-Based Authentication
- bcrypt Password Hashing
- Role-Based Access Control
- Protected API Endpoints
- User Credential Validation

## Testing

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

## Project Limitations

- AI model currently uses synthetic training data.
- Verified real-world incident datasets are limited.
- GPS accuracy depends on satellite signal availability.
- Live communication requires internet connectivity.
- Continuous GPS tracking may increase battery consumption.
- Official hazard maps are not integrated for all tourist destinations.

## Future Enhancements

- Integration with real-world tourist incident datasets.
- Integration with official government hazard maps.
- Improved AI risk prediction accuracy.
- Offline emergency communication.
- Integration with emergency response services.
- Multilingual tourist support.
- Wearable device integration.
- Improved location tracking and battery optimization.

## Project Outcome

The proposed system demonstrates how Artificial Intelligence, GPS tracking, Geo-Fencing and real-time communication can be combined to support proactive tourist safety monitoring and emergency incident management.

## Project Domain

- Artificial Intelligence
- Machine Learning
- Geographic Information Systems (GIS)
- Mobile Application Development
- Public Safety
- Location-Based Services



## Contributors

- Add Team Member Names: Keerthana D, Maha Shree M, Atchaya B
- Add Register Numbers : 212224040155, 212224110035, 212224220015





