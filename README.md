MAX30102 Heart Rate & SpO2 Monitor — مراقب النبض وتشبع الأكسجين

A real-time vital signs monitoring project using an **ESP32** microcontroller and **MAX30102** optical sensor to measure heart rate (**BPM**) and blood oxygen saturation (**SpO2**), paired with a bilingual (Arabic/English) web interface over USB Serial (**115200** baud).

---

## Key Features
* **Finger Presence Detection:** Starts the measurement cycle only when finger placement on the sensor is detected.
* **20–30 Second Measurement Window:** Captures sensor signals to determine heart rate (**BPM**) and blood oxygen saturation (**SpO2**) over a **20 to 30 second** period.
* **Early Removal Protection:** Halts immediately without recording a reading if the finger is removed early, indicating that the finger was lifted.
* **Result Locking:** Locks (`Locked`) the reading once the 20–30 second measurement cycle finishes so it remains clearly visible even after removing the finger.
* **Evaluation, Guidance & History:** Displays a reading status evaluation, steps to improve measurement accuracy, general healthy habits, a log of recent readings, and bilingual (**Arabic / English**) support.

---

## Hardware Components
* **Controller Board:** ESP32 (reads sensor data and communicates via USB Serial at `115200` baud)
* **Optical Sensor:** MAX30102 (measures heart rate and SpO2 via `I2C`)
* **Breadboard:** Organizes and secures circuit connections during testing and operation
* **Jumper Wires:** Connect the MAX30102 pins (`VIN`, `GND`, `SDA`, `SCL`) to the ESP32
* **USB Cable:** Connects the ESP32 to the computer for power and serial data transfer

---

## Project Team
* **Ashrakat Ayman Mahmoud** (ID: `26030232`) — G6
* **Habiba Ahmed Mohammed** (ID: `26030311`) — G6
