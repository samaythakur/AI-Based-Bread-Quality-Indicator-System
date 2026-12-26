# AI-Based Bread Quality Indicator System

This is a small, low-cost device that warns when bread is going bad. A gas sensor checks for spoilage gases, and a camera looks for mold. In our demos, the image model labeled the test slice as moldy and the web page raised the alert. The image model reached about 93% in validation, but we did not measure the whole system.

[Report](Report%20%26%20PPT/Report.pdf) | [Slides](Report%20%26%20PPT/PPT.pptx) | [Video](https://samaythakur.vercel.app/media/bread_video.mp4) | [Project page](https://samaythakur.vercel.app/#bread-quality-indicator)

| Made for | When | Team | Tools |
|---|---|---|---|
| Mini project, sixth semester | June 2026 | 4 students | ESP32-CAM, MQ-135, Arduino IDE, Python, TensorFlow/Keras, MobileNetV2, Flask |

## See it work

[![Web dashboard marking a slice of bread as spoiled](images/demo.gif)](https://samaythakur.vercel.app/media/bread_video.mp4)

*The model says moldy and the web page shows spoiled. The gas sensor reports fresh here. [Watch the video](https://samaythakur.vercel.app/media/bread_video.mp4).*

![The full setup on the test board: ESP32-CAM, gas sensor, light and buzzer](images/setup.jpg)

*The full setup on the test board.*

![Training graph: accuracy and loss over 12 rounds](images/training.jpg)

*Training graph for the image model. The best validation accuracy is about 93%.*

## The project, start to end

### 1. The problem

Bread can begin to spoil before it is visible. We wanted to build a small, low-cost device that gives a warning. I worked in a team of four. I shared the wiring, trained the image model, made the web page and wrote the report.

### 2. The basic idea

Spoiling food releases gases, and mold later becomes visible. These are two different signs. A gas sensor can detect the first, and a camera can detect the second, so using both covers more cases than using only one.

### 3. What we chose, and why

Each task was placed where it fits best.

- **Gas check on the board:** It does not depend on the laptop or the Wi-Fi.
- **Image model on a laptop:** The small board does not have enough memory to run it.
- **Either sign means spoiled:** Missing spoiled food is worse than a false alarm.

### 4. How it works

The ESP32-CAM board checks the MQ-135 gas sensor and is programmed to switch on a red light and a buzzer when gas is detected. Every five seconds, it also sends a photo to the laptop, where the model labels it as fresh or moldy. A web page asks the board for both results every two seconds and shows the final decision.

### 5. How the model was trained

I used MobileNetV2, a model that already recognizes general shapes and textures, and trained only a small new part on bread photos. Training stopped after 12 rounds, when the result no longer improved.

- **About 93%** was the best accuracy on validation photos, read from the training graph.
- **0.25, not 0.5** is the mold limit. It catches more mold but accepts more false alarms.

### 6. A problem we solved

In one test, the model labeled the bread as moldy, but the event log still ended with “FRESH”. The board was resetting the final result whenever the gas sensor was normal. The web page now makes the final decision from both signals, and the log in the later demo ends with “SPOILED”.

### 7. The result

In the recorded demos, the model labeled the test slice as moldy and the web page showed “SPOILED”. The gas sensor reported “FRESH” in those clips. We did not measure how often the whole system is right.

### 8. What can go wrong

The device has four known weak points.

- **Gas alarm not proven:** The recorded demos show only the camera raising an alert.
- **Mold without gas:** It appears on the web page, but the buzzer stays silent and the green light stays on.
- **A slow buzzer:** The code waits about four seconds after the red light before the buzzer starts.
- **Other smells:** They can cause a false alarm.

### 9. What I would do next

I would first test the gas alarm on its own with a known gas source. I would then connect the camera result to the buzzer, and count the mistakes on a fixed set of fresh and spoiled samples. I developed the image side further in SmartQC.

### 10. What I learned

Each part of a system should be tested separately. If one part works, it can hide that another has not been proven.

## In one picture

```mermaid
flowchart LR
    S0["<b>Sense</b><br/>The MQ-135 checks for spoilage gases"]
    S1["<b>Capture</b><br/>The ESP32-CAM takes a photo every 5 seconds"]
    S2["<b>Classify</b><br/>A laptop labels it fresh or moldy"]
    S3["<b>Decide</b><br/>The dashboard says spoiled if either signal does"]
    S4["<b>Alert</b><br/>Gas triggers the red LED and buzzer. Both signals show on the dashboard"]
    S0 --> S1 --> S2 --> S3 --> S4
```

## More details

Click a line to open it.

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

The mold limit is 0.25 instead of 0.5, so the system leans toward catching mold and accepts more false alarms.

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

In the dataset on GitHub, 23 of the 129 photos set aside for validation have a copy or near copy in the training set. A result on that set would look better than it should. The accuracy also uses a limit of 0.5, while the device uses 0.25.

</details>

<details>
<summary><b>Limits</b></summary>

- The whole system was not measured, only shown in demos.
- The recorded demos do not show the gas sensor raising an alert.
- The light and buzzer respond to the gas sensor only. Mold seen by the camera shows on the dashboard but doesn’t sound the buzzer.
- While the board waits for the laptop’s answer, it can’t check the gas sensor.
- The gas sensor gives a yes or no signal, so it can’t show how spoiled the bread is.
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
<summary><b>Terms used</b></summary>

| Term | Plain meaning |
|---|---|
| **ESP32-CAM** | A small, low-cost board with Wi-Fi and a camera |
| **MQ-135** | A gas sensor that reacts to gases such as ammonia |
| **Flask** | A small Python tool for building web servers |
| **HTTP POST** | A way for one device to send data to another over a network |
| **Frozen layers** | Parts of a pretrained model that are left unchanged during training |
| **Validation** | Checking a model during training on photos kept aside from training |
| **GPIO** | General-purpose input/output: pins that read or switch things |

</details>

## Run it yourself

You need the hardware above, the Arduino IDE with ESP32 board support, and Python 3. The laptop and the board must be on the same Wi-Fi.

1. Install the Python packages: `pip install flask flask-cors tensorflow pillow numpy matplotlib`
2. Unzip the dataset into two folders side by side, one for fresh bread and one for moldy bread.
3. In `Bread CNN Code.py`, change `DATASET_DIR` to the folder that holds those two.
4. Run `Bread CNN Code.py`. The first run trains the model, then the server starts and prints the laptop's IP address.
5. In `ESP32_CAM_Code.ino`, enter your Wi-Fi details and that IP address, then upload it to the board.
6. Open `Bread Web App Code.html` in a browser and enter the board's IP address.

## What is in this repository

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
