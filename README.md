# 🤖 EV3 Autonomous Rescue Robot (RobotC)

![Status](https://img.shields.io/badge/Status-Archived-lightgrey) ![Language](https://img.shields.io/badge/Language-RobotC-blue) ![Platform](https://img.shields.io/badge/Platform-LEGO%20Mindstorms%20EV3-yellow)

Autonomous navigation firmware written in **RobotC** for a **LEGO Mindstorms EV3** robot, developed by team **Golden Warm** (ITI Galileo Galilei, Livorno) for the Grosseto robotics competition (*2nd place among ITI teams*).

---

## ⚙️ Hardware Configuration

| Port | Name | Component | Role |
| :--- | :--- | :--- | :--- |
| `S1` | `LightL` | EV3 Color Sensor | Left line & color detection |
| `S2` | `Giroscopio` | EV3 Gyro Sensor | Closed-loop angular rotations |
| `S3` | `Distanza` | EV3 Ultrasonic Sensor | Obstacle distance detection |
| `S4` | `LightR` | EV3 Color Sensor | Right line & color detection |
| `motorA` | `Lmotor` | EV3 Large Motor (PID + Encoder) | Left wheel drive |
| `motorD` | `Rmotor` | EV3 Large Motor (PID + Encoder) | Right wheel drive |

---

## ✨ Key Features (`LinefollowColore.c`)

* **Dual-Sensor Line Following:** Computes real-time luminance from raw RGB values using integer bit-shift arithmetic (`(77*R + 150*G + 29*B + 128) >> 8`) to track the path and realign smoothly (`calcoloLuminosita`, `riallinea`).
* **HSV Green-Marker Detection:** Uses Hue and Saturation thresholds (`controlloVerde`) to recognize intersection markers:
  * **Single Green:** Advances via encoder (`avantiEncoder`) and executes a 90° turn (`singoloVerde`).
  * **Double Green:** Executes a 180° U-turn (`doppioVerde`).
* **Gyroscope-Assisted Turning:** Resets and polls the gyro sensor (`ruota`) for accurate 90° and 180° rotations.
* **Ultrasonic Obstacle Avoidance:** Detects obstacles within 10 cm (`CMDISTANZA`) and executes an encoder + gyro detour sequence (`blocco`).

---

## 📂 Files

* `LinefollowColore.c` — Main competition firmware with dual RGB/HSV color sensing, gyroscope turns, encoder movement, and obstacle avoidance.
* `Segui.c` *(optional)* — Early baseline line-follower using reflected light intensity.

---

*Archived high school robotics project (2024).*
