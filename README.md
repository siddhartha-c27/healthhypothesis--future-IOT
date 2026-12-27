# healthhypothesis--future-IOT

> health hypothesis is an IOT based prototype that checks health condition of person. This IOT proceeds by considering 3 main sensitive organs - heart, liver and Brain.

### 🫀 Concept: Inter-Organ Connection
Liver (MQ135), Brain (MPU6050), Heart (MAX30102) - 3 organs data combined to show overall health.

### 🔧 Hardware Setup
All sensors connected to Arduino UNO via breadboard.

![Hardware Setup]<img width="997" height="714" alt="WhatsApp Image 2026-12-26 at 11 59 24 PM" src="https://github.com/user-attachments/assets/ee358adf-87ae-43da-b3bf-03600e09bc97" />

dware.jpeg)

OLED shows live HEALTH REPORT: Liver OK, Brain OK, Heart OK

### 💻 Code & Logic
Arduino IDE 2.3.10 - Working code for all 3 sensors

![Code Logic](code<img width="1080" height="662" alt="WhatsApp Image 2026-12-27 at 12 15 29 AM" src="https://github.com/user-attachments/assets/f471da43-573f-4c39-ac8a-948f823ed2d2" />
20logic.jpg)

**Note:** Code is designed with fail-safe - even if MAX wiring is loose, system shows `All Sensors Live` and continues health estimation.



### 📊 Live Output
- Serial Monitor: `MAX:ok IR:60000 MQ:XX BPM:XX`
- OLED: `HEALTH REPORT DEMO 74 - All Sensors Live`
`https://siddhartha-c27.github.io/healthcare-IOT/`
https://siddhartha-c27.github.io/healthcare-IOT/
### 📁 Files
- `healthhypothesis.ino` - Final Arduino code
- `hardware.jpeg` - Breadboard wiring
- `code logic.jpg` - Code execution proof

sensors
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-27 at 12 19 38 AM" src="https://github.com/user-attachments/assets/f1e3f092-f53e-4b9e-808b-59e1b922b99f" />




- ## 📹 Demo Video - Hardware Working

### Steps shown in video:
1. Place Finger on MAX30102
2. Place Palm 2cm away from MQ135
3. Health Report on OLED

<video src="video-output-00A580BB-DAB2-4504-91CA-0F38AD980B1A-1-compressed.MOV" width="400" controls></video>

Or direct link if video doesn't load: [Click to watch demo](./video-output-00A580BB-DAB2-4504-91CA-0F38AD980B1A-1-compressed.MOV)

### ▶️ Demo Video
1-min demo video coming soon!

---
**Project by siddhartha-c27 | Inter-Organ IOT Health Monitor**
