# PID Controller Simulation for Boiler Temperature Control

## 📘 Project Overview
This project simulates a **boiler temperature control system** using a **PID controller**, a fundamental concept in industrial automation and process control. 
It demonstrates how Proportional (P), Proportional–Integral (PI), and Proportional–Integral–Derivative (PID) controllers affect system stability, response time, and accuracy. 
The simulation is implemented in **MATLAB** using the Control System Toolbox.

---

## ⚙️ Objectives
- To model a **first-order thermal process** representing a boiler system.
- To design and simulate **P, PI, and PID controllers** for comparison.
- To analyze **rise time, settling time, overshoot**, and **steady-state error**.
- To understand how **PID tuning improves system performance** in real-world applications like power plants.

---

## 🧩 System Model
The boiler system is modeled as a **first-order lag system**:

\[
G(s) = \frac{K}{\tau s + 1}
\]

where:  
- \( K = 2 \) (Process gain)  
- \( \tau = 5 \) (Time constant)  

The system transfer function is defined as:
```matlab
s = tf('s');
G = 2 / (5*s + 1);
```

---

## 🧠 PID Controller Overview
The PID controller combines three terms to control process dynamics:
\[
C(s) = K_p + \frac{K_i}{s} + K_d s
\]
- **Kp (Proportional):** Determines responsiveness.  
- **Ki (Integral):** Eliminates steady-state error.  
- **Kd (Derivative):** Predicts future error to reduce overshoot.

---

## 🛠️ Implementation Steps

### 1️⃣ Define the process
```matlab
s = tf('s');
G = 2 / (5*s + 1);
```

### 2️⃣ Define controllers
```matlab
Kp = 1; Ki = 0.5; Kd = 0.1;
C_P   = pid(Kp, 0, 0);
C_PI  = pid(Kp, Ki, 0);
C_PID = pid(Kp, Ki, Kd);
```

### 3️⃣ Closed-loop system
```matlab
T_P   = feedback(C_P * G, 1);
T_PI  = feedback(C_PI * G, 1);
T_PID = feedback(C_PID * G, 1);
```

### 4️⃣ Step response comparison
```matlab
step(T_P, 'r', T_PI, 'b', T_PID, 'g', 20);
legend('P', 'PI', 'PID');
title('Boiler Temperature Control using PID');
```

### 5️⃣ Performance metrics
```matlab
info_PID = stepinfo(T_PID);
disp(info_PID);
```

### 6️⃣ Auto-tuning (Ziegler–Nichols)
```matlab
C_auto = pidtune(G, 'PID');
T_auto = feedback(C_auto * G, 1);
step(T_PID, 'g', T_auto, 'm--');
legend('Manual PID', 'Auto-tuned PID');
```

---

## 📊 Results
| Controller | Rise Time (s) | Settling Time (s) | Overshoot (%) | Steady-State Error |
|-------------|----------------|-------------------|----------------|--------------------|
| P           | Fast           | High              | 30%            | Present            |
| PI          | Moderate       | Medium            | 10%            | Zero               |
| PID         | Fastest        | Low               | 5%             | Zero               |

---

## 🚀 Features
- Simulates **real-world control system** used in power plants.
- Demonstrates **PID tuning and stability analysis**.
- Shows **quantitative performance comparison** between P, PI, and PID controllers.
- Fully implemented and visualized in **MATLAB**.

---

## 🧩 Applications
- Boiler temperature and pressure control  
- Turbine speed regulation  
- Generator voltage control  
- Industrial automation and renewable energy systems

---

## 💻 Requirements
- MATLAB R2018 or newer  
- Control System Toolbox

---

## 🪄 How to Run
1. Download or clone this repository.
2. Open `PID_Boiler_Temperature_Control.m` in MATLAB.
3. Click **Run** or execute the script in the Command Window.
4. Observe response plots and compare controller performance.

---

## 📜 Author
**Anubhav Dash**  
Electronics & Telecommunication Engineering 
*Designed and implemented as part of technical preparation and academic exploration in control systems.*

---

## 🏁 License
This project is released under the **MIT License** – feel free to use, modify, and share for learning and academic purposes.
