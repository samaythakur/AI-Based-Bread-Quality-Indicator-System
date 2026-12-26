# AI-Based Bread Quality Indicator System

A small, low-cost device that warns you when bread is going bad. A gas sensor smells for spoilage and a camera looks for mold. It worked as a prototype with a light, a buzzer and a web page, but we did not measure how often it is right.

[Report](Report%20%26%20PPT/Report.pdf) | [Slides](Report%20%26%20PPT/PPT.pptx) | [Video](https://samaythakur.vercel.app/media/bread_video.mp4) | [Project page](https://samaythakur.vercel.app/#bread-quality-indicator)

| Made for | When | Team | Tools |
|---|---|---|---|
| Mini project, sixth semester | June 2026 | 4 students | ESP32-CAM, MQ-135, Arduino IDE, Python, TensorFlow/Keras, MobileNetV2, Flask |

## See it work

[![Web dashboard marking a slice of bread as spoiled](images/demo.gif)](https://samaythakur.vercel.app/media/bread_video.mp4)

*The web dashboard marking bread as spoiled. [Watch the video](https://samaythakur.vercel.app/media/bread_video.mp4).*

![The full setup on the test board: ESP32-CAM, gas sensor, light and buzzer](images/setup.jpg)

*The full setup on the test board.*

## The project, start to end

**1. The problem**

- A camera sees mold only once it is visible.
- A gas sensor can react to spoilage but can’t see it.
- So we used both.

**2. My part**

- Team of four.
- I shared the wiring, trained the image model, made the web page and wrote the report.

**3. How it works**

- Gas sensor finds spoilage gas: red light and buzzer switch on.
- Camera sends a photo to a laptop every 5 seconds.
- The model on the laptop says fresh or moldy.
- The web page says “spoiled” if either one finds a problem.

**4. The result**

- A working prototype in real time.
- It raised alerts on spoiled samples in our demos.

**5. What is missing**

- We did not measure its accuracy.
- The buzzer reacts only to gas, not to mold seen by the camera.

**6. What I did next**

- I built SmartQC, which takes the image side further and measures it.

**7. What I learned**

- A demo shows that something can work.
- Only measuring shows how often.

## In one picture

```mermaid
flowchart TD
    S0["<b>Sense</b><br/>The MQ-135 checks for spoilage gases"]
    S1["<b>Capture</b><br/>The ESP32-CAM takes a photo every 5 seconds"]
    S2["<b>Classify</b><br/>A laptop labels it fresh or moldy"]
    S3["<b>Decide</b><br/>The dashboard says spoiled if either signal does"]
    S4["<b>Alert</b><br/>Gas triggers the red LED and buzzer. Both signals show on the dashboard"]
    S0 --> S1 --> S2 --> S3 --> S4
```

## Questions and answers

Click a line to open it.

<details>
<summary><b>What questions</b></summary>

**What parts did you use?**<br>
An ESP32-CAM board, an MQ-135 gas sensor, two LEDs, a buzzer and a laptop.

**What does the gas sensor tell you?**<br>
Only yes or no in our setup. It can’t say how spoiled the bread is.

**What runs where?**<br>
The board checks gas and gives alerts. The laptop runs the image model.

**What was your own part?**<br>
I shared the wiring, trained the image model, made the web page and wrote the report.

</details>

<details>
<summary><b>Why questions</b></summary>

**Why use two signals?**<br>
Each covers what the other misses. Gas can come before mold is visible, and the camera shows what gas can’t.

**Why not run the model on the board?**<br>
The ESP32-CAM has too little memory for this model, so it sends photos to a laptop.

**Why say “spoiled” if only one finds a problem?**<br>
Missing bad food is worse than a false alarm.

**Why is the mold limit 0.25 and not 0.5?**<br>
To lean toward catching mold, even if that means more false alarms.

</details>

<details>
<summary><b>How questions</b></summary>

**How does a photo reach the laptop?**<br>
The board sends it over Wi-Fi every 5 seconds, and the laptop sends back the result.

**How did you train the model?**<br>
MobileNetV2 with its layers frozen and a small new part on top, using 128 × 128 photos.

**How accurate is it?**<br>
We didn’t measure the full system, so I can’t give an honest number.

**How is it different from SmartQC?**<br>
This one combines hardware and gas sensing. SmartQC uses only images, runs as a Windows app and has measured results.

</details>

<details>
<summary><b>What if questions</b></summary>

**What if the two signals disagree?**<br>
The web page says spoiled. The buzzer sounds only for gas, and I would change that.

**What if the Wi-Fi drops?**<br>
The gas sensor, light and buzzer still work. Only the image check stops.

**What if the room has other smells or gases?**<br>
It could give a false alarm. I would use the sensor’s analog reading and calibrate it for the room.

**What if you did it again?**<br>
I would test a fixed set of fresh and spoiled samples, and count misses and false alarms.

</details>

## More details

Click a line to open it.

<details>
<summary><b>Step by step</b></summary>

| Step | What happens |
|---|---|
| **1. Gas check** | The MQ-135 board gives a yes or no signal, read about ten times a second when there is no alert |
| **2. Local alert** | Yes switches on the red LED and buzzer. No keeps the green LED on |
| **3. Photo** | Every 5 seconds, the ESP32-CAM sends a photo to the laptop over Wi-Fi |
| **4. Prepare** | The laptop resizes it to 128 × 128 |
| **5. Classify** | MobileNetV2 gives a mold score from 0 to 1. Above 0.25 counts as moldy |
| **6. Reply** | The laptop returns fresh or moldy, with a confidence |
| **7. Dashboard** | The web page asks the board for both results every 2 seconds and shows live video |

The mold limit is 0.25 instead of 0.5, so the system leans toward catching mold and accepts more false alarms.

</details>

<details>
<summary><b>Decisions and trade-offs</b></summary>

| Decision | Why |
|---|---|
| **Dashboard says spoiled if either signal does** | Missing spoiled food is worse than a false alarm |
| **Run the image model on a laptop** | The ESP32-CAM is too small for this model |
| **Keep the gas check on the board** | It still works if the laptop can’t be reached |

</details>

<details>
<summary><b>Limits</b></summary>

- Overall accuracy was not measured, only shown in demos.
- The light and buzzer respond to the gas sensor only. Mold seen by the camera shows on the dashboard but doesn’t sound the buzzer.
- While the board waits for the laptop’s answer, it can’t check the gas sensor.
- The gas sensor gives a yes or no signal, so it can’t show how spoiled the bread is.
- Image results depend on lighting and camera position.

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
| [Demonstration](Demonstration) | More demo videos |
| [Dataset](Dataset-Fresh%20%26%20Mold%20Bread%20Images) | Photos of fresh and moldy bread |
| [Report](Report%20%26%20PPT/Report.pdf) | Design, wiring and code |

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
