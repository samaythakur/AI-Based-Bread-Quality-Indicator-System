# AI-Based Bread Quality Indicator System

This low-cost embedded system combines a gas sensor with a camera-based image model. It detects bread spoilage and raises an alert on a web page. The image model reached about 93% accuracy in validation, and the accuracy of the complete system has not yet been measured.

[Report](Report%20%26%20PPT/Report.pdf) | [Slides](Report%20%26%20PPT/PPT.pptx) | [Video](https://samaythakur.vercel.app/media/bread_video.mp4) | [Project page](https://samaythakur.vercel.app/#bread-quality-indicator)

| Made for | When | Team | Tools |
|---|---|---|---|
| Mini project, sixth semester | February – June 2026 | 4 students | ESP32-CAM, MQ-135, Arduino IDE, Python, TensorFlow/Keras, MobileNetV2, Flask |

## Demonstration

[![Web dashboard marking a slice of bread as spoiled](images/demo.gif)](https://samaythakur.vercel.app/media/bread_video.mp4)

*The model says moldy and the web page shows spoiled. The gas sensor reports fresh here. [Watch the video](https://samaythakur.vercel.app/media/bread_video.mp4).*

![The full setup on the test board: ESP32-CAM, gas sensor, light and buzzer](images/setup.jpg)

*The full setup on the test board.*

![Training graph: accuracy and loss over 12 rounds](images/training.jpg)

*Training graph for the image model. The best validation accuracy is about 93%.*

## Introduction

Bread can begin to spoil before any change can be seen. The aim was to build a small, low-cost device that gives a warning both at an early stage, when the bread still looks normal, and at a later stage, when mold is visible.

The project was completed by a team of four. I shared the wiring, trained the image model, developed the web page and prepared the report.

## Approach

Spoiling food releases gases, and visible mold appears later. A gas sensor can detect the first sign, and a camera can detect the second. Either sign is enough to mark the bread as spoiled, because missing spoiled food is a more serious error than a false alarm.

## System design

The system uses an ESP32-CAM, a small, low-cost board with Wi-Fi and a camera. The board reads an MQ-135 gas sensor about ten times a second. It is programmed to switch on a red light and a buzzer when gas is detected. This check does not depend on the laptop or the Wi-Fi connection.

Every five seconds, the board also sends a photo to a laptop, where the model classifies it as fresh or moldy. A web page combines both results and displays the final decision.

## Model training

The image model is based on [MobileNetV2](https://arxiv.org/abs/1801.04381), and only a small new part was trained on photos of bread. The dataset has 297 fresh and 352 moldy photos, divided into 80% for training and 20% for validation. The highest validation accuracy was about 93%, read from the training graph. A later review found that some photos appear more than once in the dataset, so a result on it would be overestimated.

## Fault analysis

In one test, the model classified the bread as moldy, but the event log ended with “FRESH”. The board was resetting the final result whenever the gas reading was normal. The web page now makes the final decision from both signals, and the log in the later demonstration ends with “SPOILED”.

## Results

In the recorded demonstrations, the model classified the test slice as moldy and the web page displayed “SPOILED”. The gas sensor reported “FRESH” in the same recordings, so they show only the camera raising an alert.

## Limitations and future work

The light and the buzzer respond only to the gas sensor. The sensor gives a yes or no signal, so it cannot show how spoiled the bread is, and the image result depends on the lighting and the position of the camera.

Future work would first test the gas alarm separately with a known gas source. The camera result would then be connected to the buzzer. The image classification work was developed further in [SmartQC](https://github.com/samaythakur/SmartQC-On-Device-Visual-Quality-Inspection).

## Conclusion

The prototype shows camera-based detection of mold on low-cost hardware. It also shows that each part must be tested separately, because one working part can hide a fault in another.

The [project page](https://samaythakur.vercel.app/#bread-quality-indicator) gives the complete explanation, with pictures and references.

## Technical details

Select a line to open it.

<details>
<summary><b>Step by step</b></summary>

| Step | What happens |
|---|---|
| **1. Gas check** | The MQ-135 board gives a yes or no signal, read about ten times a second when there is no alert |
| **2. Local alert** | Yes switches on the red LED at once, and the buzzer about four seconds later. No keeps the green LED on |
| **3. Photo** | Every 5 seconds, the ESP32-CAM sends a photo to the laptop over Wi-Fi |
| **4. Prepare** | The laptop resizes it to 128 × 128 |
| **5. Classify** | MobileNetV2 gives a mold score from 0 to 1. Above 0.25 counts as moldy |
| **6. Reply** | The laptop returns fresh or moldy, with a confidence |
| **7. Dashboard** | The web page asks the board for both results every 2 seconds and shows live video |

The mold limit is 0.25 instead of 0.5, which catches more mold but gives more false alarms.

</details>

<details>
<summary><b>Image model numbers</b></summary>

| Setting | Value |
|---|---|
| **Base model** | MobileNetV2, already trained on everyday pictures, with its layers frozen |
| **Photo size** | 128 × 128 |
| **Photos in the dataset** | 649: 297 fresh and 352 moldy |
| **Split** | 80% for training, 20% for validation |
| **Training** | Up to 15 rounds, stopping after 3 without improvement |
| **Best validation accuracy** | About 93%, at round 9 of 12 |

The graph is in the report. Its steps suggest that this run used an earlier, smaller set of about 71 validation photos.

In the dataset on GitHub, 23 of the 129 photos set aside for validation have a copy or near copy in the training set. A result on that set would therefore be overestimated. The accuracy also uses a limit of 0.5, while the device uses 0.25.

</details>

<details>
<summary><b>Detailed limitations</b></summary>

- The accuracy of the complete system has not yet been measured.
- The recorded demos do not show the gas sensor raising an alert.
- The light and buzzer respond to the gas sensor only. Mold seen by the camera shows on the dashboard but does not sound the buzzer.
- While the board waits for the laptop’s answer, it cannot check the gas sensor.
- The gas sensor gives a yes or no signal, so it cannot show how spoiled the bread is.
- When gas is detected, the code pauses for about six seconds, so nothing else is checked in that time.
- Image results depend on lighting and camera position.
- The report describes an earlier version in some places, such as the pins and the gas readings. This page follows the code and the demo videos.

</details>

<details>
<summary><b>Connections and training settings</b></summary>

### Connections on the ESP32-CAM

| Part | Pin |
|---|---|
| **Green LED** | GPIO 2 |
| **Red LED** | GPIO 12 |
| **Buzzer** | GPIO 13 |
| **MQ-135 digital output** | GPIO 14 |

### Training settings

| Setting | Value |
|---|---|
| **Model** | MobileNetV2, already trained on ImageNet |
| **Photo size** | 128 × 128 |
| **Batch size** | 16 |
| **Epochs** | Up to 15 |

The pins above are from the code in this repository. The report lists different ones.

</details>

<details>
<summary><b>Terms</b></summary>

| Term | Definition |
|---|---|
| **ESP32-CAM** | The ESP32-CAM is a small, low-cost board with Wi-Fi and a camera. |
| **MQ-135** | The MQ-135 is a gas sensor that reacts to gases such as ammonia. |
| **Flask** | Flask is a small Python tool for building web servers. |
| **HTTP POST** | HTTP POST is a way for one device to send data to another over a network. |
| **Frozen layers** | Frozen layers are the parts of a pretrained model that stay unchanged during training. |
| **Validation** | Validation checks a model during training on photos that were kept aside. |
| **GPIO** | General-purpose input/output pins read signals or switch devices. |

</details>

## How to run it

You need the hardware above, the Arduino IDE with ESP32 board support, and Python 3. The laptop and the board must be on the same Wi-Fi.

1. Install the Python packages: `pip install flask flask-cors tensorflow pillow numpy matplotlib`
2. Unzip the dataset into two folders side by side, one for fresh bread and one for moldy bread.
3. In `Bread CNN Code.py`, change `DATASET_DIR` to the folder that holds those two.
4. Run `Bread CNN Code.py`. The first run trains the model, then the server starts and prints the laptop's IP address.
5. In `ESP32_CAM_Code.ino`, enter your Wi-Fi details and that IP address, then upload it to the board.
6. Open `Bread Web App Code.html` in a browser and enter the board's IP address.

## Repository contents

| File or folder | What it is |
|---|---|
| [Bread CNN Code.py](Software%20Implementation/Bread%20CNN%20Code.py) | Trains the image model and runs the server |
| [ESP32_CAM_Code.ino](Software%20Implementation/ESP32_CAM_Code/ESP32_CAM_Code.ino) | Code for the board |
| [Bread Web App Code.html](Software%20Implementation/Bread%20Web%20App%20Code.html) | The dashboard |
| [Hardware Implementation](Hardware%20Implementation) | Photos of each part and the wiring |
| [Demonstration](Demonstration) | Five short demo videos, in order |
| [Dataset](Dataset-Fresh%20%26%20Mold%20Bread%20Images) | Photos of fresh and moldy bread |
| [Report](Report%20%26%20PPT/Report.pdf) | Design, wiring and code |

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
