# 🌡️ Adaptive Multi-Sensor Comfort Control

A powerful Home Assistant blueprint that intelligently controls your thermostat using **time-based modes**, **multiple temperature sensors**, and **adaptive feedback tuning** to maintain consistent comfort throughout your home.

---

## 🚀 What This Blueprint Does

This automation goes beyond simple schedules or fixed setpoints. It dynamically adjusts your thermostat by:

- Using **multiple temperature sensors** (not just the thermostat)
- Allowing **different comfort strategies throughout the day**
- Automatically correcting for temperature drift using **feedback control**
- Adjusting cooling behavior based on **humidity**
- Maintaining proper separation between heating and cooling setpoints

---

## 🧠 How It Works

Every 5 minutes, the automation:

1. **Determines the active mode**
   - Based on user-defined time windows
   - Priority is top-down (Mode 1 overrides Mode 2, etc.)

2. **Selects which sensors to use**
   - Each mode can use one or more sensors
   - Falls back to the main sensor if none are selected

3. **Combines sensor readings**
   - Average → balanced comfort  
   - Lowest → prioritizes coldest room  
   - Highest → prioritizes warmest room  

4. **Calculates comfort error**
   - Difference between actual temp and desired comfort target

5. **Applies adaptive correction**
   - Automatically adjusts heating/cooling based on how far off you are

6. **Adjusts for humidity**
   - High humidity slightly increases cooling

7. **Sets thermostat range**
   - Maintains a minimum 2°F separation between heat and cool

---

## 🏠 Why This Is Better

### Compared to standard thermostats:
- ✅ Uses **multiple rooms**, not just one sensor  
- ✅ Adapts automatically instead of fixed schedules  
- ✅ Handles **real-world imbalance** (hot/cold rooms)  
- ✅ Works great with **remote sensors (bedroom, nursery, etc.)**

---

## ⚙️ Configuration Guide

### 1. Required Inputs

- **Thermostat** (climate entity)
- **Main Temperature Sensor** (fallback)
- **Outdoor Temperature Sensor**
- **Indoor Humidity Sensor**

---

### 2. Default Settings

Used when no mode is active:
- Comfort target (e.g., 70.5°F)
- Base heat setpoint
- Base cool setpoint

---

### 3. Modes (Up to 6)

Each mode includes:

- ✅ Enable/Disable toggle  
- 🕒 Start and End time  
- 🌡️ Sensor selection (multi-select)  
- 📊 Sensor calculation method:
  - Average
  - Lowest
  - Highest  
- 🎯 Comfort target  
- 🔥 Base heat setpoint  
- ❄️ Base cool setpoint  

---

### 🔝 Mode Priority

Modes are evaluated **top to bottom**:

👉 First active mode wins.

---

## 💡 Example Setup

### Typical Home

| Mode     | Time         | Sensors             | Strategy                     |
|----------|-------------|---------------------|------------------------------|
| Night    | 10 PM–6 AM  | Bedroom sensors     | Lowest (sleep comfort)       |
| Day      | 6 AM–5 PM   | Main living area    | Average                      |
| Evening  | 5 PM–10 PM  | Living + kitchen    | Average                      |
| Guest    | Custom      | Guest room          | Highest (keep warm)          |

---

## 🎯 Sensor Strategy Tips

- **Average** → Best general use  
- **Lowest** → Prevents cold rooms (great for bedrooms at night)  
- **Highest** → Prevents hot spots (good for upstairs cooling)

---

## 🌡️ Tuning Tips

### Feels too cold during the day?
→ Increase **comfort target** OR raise **base heat**

### Feels too warm at night?
→ Lower **comfort target** OR lower **base cool**

### System reacts too slowly?
→ Increase correction factors (advanced users)

### Too much cooling when humid?
→ Lower humidity threshold

---

## ⚠️ Things to Know

- Thermostat setpoints are **rounded to whole numbers**
- Minimum heat/cool separation is enforced (2°F)
- If no sensors are selected in a mode → falls back to main sensor
- Time windows **can cross midnight**

---

## 🔧 Advanced Behavior

- Feedback control scales with temperature error
- Small errors = small adjustments  
- Large errors = stronger correction  
- Helps prevent overshooting and oscillation

---

## 🧩 Best Use Cases

- Homes with **multiple floors**
- Rooms that heat/cool unevenly
- Smart homes with **many temp sensors**
- Families with **different comfort needs throughout the day**

---

## 🙌 Credits / Inspiration

Built for Home Assistant users who want:
- Better comfort
- Smarter automation
- More control than standard thermostats provide
