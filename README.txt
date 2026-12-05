# ISS Tracker and Pass Predictor

A real-time International Space Station (ISS) orbital tracker and overhead pass predictor built with Python and Streamlit, using live Two-Line Element orbital feeds.

**Live App:** https://iss-tracker-and-pass-predictor.streamlit.app/ 

---

## Features

- **Real-Time ISS Tracking:** Computes and displays the current latitude, longitude, altitude, and orbital velocity of the ISS.
- **Ground Track Visualization:** Plots the station's current position and upcoming orbital path on an interactive map.
- **Overhead Pass Predictions:** Calculates upcoming visible and overhead pass windows (rise, maximum elevation, and set times) for a user-specified location.
- **Live Orbital Data:** Fetches updated TLE sets automatically from Live ARISS to keep orbital propagation accurate.

## Tech Stack

- **Language:** Python
- **Frontend / Deployment:** Streamlit & Streamlit Community Cloud
- **Orbital Propagation & Mapping:** `Skyfield, Plotly`

Developed by Aryav Singh, aryav.singh.as@gmail.com 