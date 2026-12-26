# AI-Based-Bread-Quality-Indicator-System

<!-- summary -->
# Summary

- **Problem:** A camera sees mold only once it is visible. A gas sensor can react to spoilage but can't see it.
- **What I did:** In a team of four, I shared the wiring, trained the image model, made the web page and wrote the report.
- **Result:** A working prototype that raises a light, a buzzer and a web alert.
- **Limit:** We did not measure how often the whole system is right.
- **Tools:** ESP32-CAM, MQ-135, Arduino IDE, Python, TensorFlow/Keras, MobileNetV2, Flask

<!-- demo -->
# Demo

[![Web dashboard marking a slice of bread as spoiled](images/demo.gif)](https://samaythakur.vercel.app/media/bread_video.mp4)

*The web dashboard marking bread as spoiled. [Watch the video](https://samaythakur.vercel.app/media/bread_video.mp4). More clips are in the [Demonstration](Demonstration) folder.*

![The full setup on the test board: ESP32-CAM, gas sensor, light and buzzer](images/setup.jpg)

*The full setup. Read the [report](Report%20%26%20PPT/Report.pdf).*

# Project Overview
- Developed an AI-Based Bread Quality Indicator System for real-time bread spoilage detection using ESP32-CAM and MQ-135 gas sensor.
- Implemented gas-based spoilage detection by monitoring ammonia, carbon dioxide, and volatile organic compounds released during bread decomposition.
- Integrated CNN-based image analysis using TensorFlow/Keras and MobileNetV2 for fresh vs moldy bread classification.
- Designed a hybrid embedded system combining gas sensing, AI image processing, Wi-Fi communication, and real-time monitoring.
- Built a Flask-based web application for live camera streaming, spoilage monitoring, and system status visualization.
- Implemented automated alert mechanisms using LEDs and buzzer indicators for immediate spoilage notification.
- Ran the image model on a laptop (Flask server) over local Wi-Fi, without any cloud service. The gas check runs on the ESP32-CAM itself.
- Applied IoT, embedded systems, machine learning, computer vision, and sensor interfacing concepts for smart food quality monitoring.
- Configured the deep learning pipeline with:
  - Image Size: 128×128
  - Batch Size: 16
  - Epochs: 15
  - Transfer Learning Model: MobileNetV2

# Project Flowchart
1. Bread sample is placed near the monitoring system.
2. MQ-135 gas sensor continuously detects spoilage-related gases.
3. ESP32-CAM reads and processes sensor values.
4. Camera captures bread images for AI-based analysis.
5. CNN model classifies bread condition as:
   - Fresh
   - Moldy/Spoiled
6. The web dashboard combines both results and shows spoiled if either one does.
7. If spoilage is detected:
   - Red LED and buzzer turn ON (gas sensor only)
   - Web dashboard updates status (gas or camera)
8. If bread is fresh:
   - Green LED remains ON
9. ESP32-CAM transmits monitoring data through Wi-Fi to Flask web application.
10. If the laptop is not reachable, the gas check, LEDs, and buzzer keep working on the board. Image checks stop.

# Results & Conclusion
- Successfully developed a working AI-Based Bread Quality Indicator System capable of detecting bread spoilage in real time.
- The MQ-135 gas sensor effectively detected harmful gases released during bread decomposition, including ammonia and volatile organic compounds.
- Observed that gas sensor readings increased significantly as bread changed from fresh condition to spoiled/moldy condition.
- The CNN-based image classification model successfully differentiated between fresh and moldy bread samples using image analysis techniques.
- Real-time spoilage alerts were achieved using LEDs, buzzer notifications, and a Flask-based web monitoring dashboard.
- The ESP32-CAM successfully handled image capture, Wi-Fi communication, sensor monitoring, and embedded system control operations.
- Showed how gas sensing and image analysis can work together. The accuracy of the full system was demonstrated but not measured.
- The project showed that low-cost embedded hardware and lightweight AI models can be used for practical smart food quality monitoring applications.
- The system can help reduce food wastage, improve food safety, and support smart monitoring applications in households, bakeries, supermarkets, and food storage environments.
