# PedestrianSense 🚗

A small-scale autonomous pedestrian detection system built on the **NVIDIA Jetson Nano**.  
The robot detects pedestrians in real time using a fine-tuned AlexNet model and stops when one is in its path.

> **ENGR 696 Senior Project — San Francisco State University**  
> Jeff Ryan Soriano & Nicholas Valencia | Advisor: Prof. Hao Jiang

---

## Demo

The trained model achieved **98% accuracy** on the test set.  
The bot successfully stops in front of a pedestrian and continues moving once the path is clear.

---

## Hardware

| Component | Part | Est. Cost |
|---|---|---|
| Edge compute | NVIDIA Jetson Nano Developer Kit | $149 |
| Camera | Raspberry Pi Camera Module V2-8 | $33 |
| Distance sensor | Micro LiDAR Sensor (UART) | $20–22 |
| Chassis | Tank Car Chassis Kit | $99 |
| **Total** | | **~$303** |

---

## Software Stack

- **PyTorch** — model training & inference  
- **Torchvision** — AlexNet backbone (pretrained on ImageNet, fine-tuned on custom dataset)  
- **OpenCV** — image preprocessing  
- **JetBot** — camera interface & robot motor control  
- **Jupyter Notebook** — development environment on Jetson Nano  

---

## Project Structure

```
PedestrianSense/
├── notebooks/
│   ├── 01_data_collection.ipynb   # Capture labeled images from the camera
│   ├── 02_train_model.ipynb       # Fine-tune AlexNet on free/person dataset
│   └── 03_live_demo.ipynb         # Real-time inference & robot control
├── requirements.txt
├── .gitignore
└── README.md
```

> **Note:** `dataset/` and `best_model.pth` are excluded from version control via `.gitignore`.  
> Collect your own data using `01_data_collection.ipynb` or use a public pedestrian dataset.

---

## Getting Started

### 1. Flash Jetson Nano & install JetBot

Follow the official [JetBot setup guide](https://github.com/NVIDIA-AI-IOT/jetbot).

### 2. Clone this repo on the Jetson Nano

```bash
git clone https://github.com/<your-username>/PedestrianSense.git
cd PedestrianSense
pip install -r requirements.txt
```

### 3. Collect training data

Open `notebooks/01_data_collection.ipynb` and capture images in two categories:
- **free** — path with no pedestrian  
- **person** — path with a pedestrian

### 4. Train the model

Open `notebooks/02_train_model.ipynb` and run all cells.  
The best model is saved as `best_model.pth`.

### 5. Run the live demo

Open `notebooks/03_live_demo.ipynb`, adjust the speed slider, and run all cells.

---

## Model Architecture

The model uses **AlexNet** pretrained on ImageNet with the final classifier layer replaced for binary classification (`free` vs `person`). Training uses **SGD** with `lr=0.001`, `momentum=0.9` for 30 epochs.

```
Dataset → Feature Extraction → Region Proposal → Positive/Negative Labeling
       → Training → Region-Based CNN → Classification → Evaluation
```

---

## Results

| Metric | Value |
|---|---|
| Test Accuracy | **98%** |
| Classes | `free`, `person` |
| Input Resolution | 224 × 224 |
| Inference Platform | Jetson Nano (CUDA) |

The LiDAR sensor was ultimately not needed — the camera-based model stopped the robot at a safe distance from pedestrians. With more time, LiDAR integration would allow even more precise stopping distances.

---

## Datasets Considered

- [PRW Dataset](http://zheng-lab.cecs.anu.edu.au/Project/project_prw.html)  
- [ETH Pedestrian Dataset](https://data.vision.ee.ethz.ch/cvl/aess/dataset/)

---

## License

MIT
