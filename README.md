# 🚗 Road Trip Fuel Cost Optimizer

## 📌 Overview
The Road Trip Fuel Cost Optimizer is a smart application that helps users minimize fuel expenses during long-distance travel.  
It calculates the most cost-effective fuel purchasing strategy based on trip details and fuel prices at different stations.

---

## 🎯 Objective
To reduce total fuel cost by deciding:
- Where to refuel
- How much fuel to buy at each station

---

## ⚙️ Technologies Used
- Python 🐍
- Streamlit (for UI)
- Basic Data Structures & Algorithms

---

## 🧠 Algorithm Used
We used a **Greedy Algorithm** approach:

- At each fuel station:
  - If a cheaper station is ahead → buy only required fuel to reach it
  - If no cheaper station → fill the tank completely

This ensures minimum total fuel cost.

---

## 🚀 Features
- Input trip details (distance, mileage, tank capacity)
- Add multiple fuel stations with prices
- Calculates optimal fuel purchase plan
- Displays total fuel cost
- Handles edge cases (like unreachable stations)

---

## 📊 How It Works
1. User enters trip details
2. Adds fuel stations (distance & price)
3. Clicks "Run Optimizer"
4. System calculates:
   - Fuel to buy at each station
   - Total cost
5. Displays optimized plan

---

## ⚠️ Edge Case Handling
- Detects if distance between stations exceeds vehicle range
- Prevents invalid inputs
- Ensures safe completion of trip

---

## 💻 How to Run the Project

### Step 1: Clone the repository
```bash
git clone https://github.com/your-username/your-repo-name.git
