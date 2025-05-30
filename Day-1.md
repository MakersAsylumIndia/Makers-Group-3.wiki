## 📅 Day 1 - Sensor Testing: Flex & IMU

### ✅ Objective
To verify the functionality and responsiveness of all **Flex Sensors** and **IMU (Inertial Measurement Unit)** sensors individually before integrating them into the glove.

### 🧪 What We Did
- Connected each **Flex Sensor** to an Arduino and monitored the analog values while bending fingers at various angles.
- Ensured that each sensor produced consistent and distinct readings correlating with finger movement.
- Calibrated the **IMU sensor** (accelerometer + gyroscope) to detect motion and orientation accurately.
- Tested the IMU by performing hand rotations (pitch, roll, and yaw) and monitored output data using a serial monitor.

### 🔍 Observations
- All **Flex Sensors** responded correctly to finger bends, with stable analog output variations.
- The **IMU** captured motion data smoothly, with minimal drift after calibration.
- Sensor values were recorded and plotted for baseline reference and future gesture mapping.

### 🛠 Next Steps
- Begin mapping specific sensor values to ASL (American Sign Language) gestures.
- Start initial prototype design of the glove integrating sensor placement.

