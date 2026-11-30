# ZebAppDetect — Zebrafish Embryo Stage Detection

**A web app that detects zebrafish embryos in images and videos and classifies their
developmental stage**, so that researchers can count and select embryos without going
through them one by one under the microscope.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![YOLOv5](https://img.shields.io/badge/YOLOv5-Ultralytics-111F68)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)

<div align="center">
<img src="static/exper/Capture_decran_2023-10-19_a_21.58.30.png" alt="Embryo detected at stage 1" width="360">

*An embryo detected and classified as `stage1`, with the model's confidence.*
</div>

## What it does

- **Image or video upload** — the model detects every embryo and draws its box and class.
- **Live mode** — runs the detection on the webcam feed.
- **Counts per class** — the results page gives the number of embryos in each of the five
  categories the model recognises: `stage1`, `stage2-4`, `advanced`, `dead` and `returned`.
- **Questionnaire and sorting pages** that guide the user after detection.

## How it works

```
image / video / webcam ──> Flask (app.py) ──> YOLOv5 detect.py
                                                        │
                       annotated image or video  <──────┤
                       counts per class          <──────┘ (parsed from the detection output)
```

The detection model is a YOLOv5 network fine-tuned on annotated microscope images of
zebrafish embryos; the trained weights (`.pt` files) are in this repository. `app.py` calls
`detect.py`, so the weights it uses are those set as default in `detect.py`.

## Run it

```bash
pip install -r requirements.txt
python app.py
```

Then open the address shown in the terminal (by default http://127.0.0.1:5000), go to
**Detection system**, upload an image of embryos and click **Detect**.

To run the detector alone on an image, video or the webcam:

```bash
python detect.py --weights <weights>.pt --source path/to/image_or_video   # or --source 0 for the webcam
```

## Repository structure

```
app.py                Flask application (pages, upload, live mode, counts per class)
templates/, static/   web interface
detect.py, train.py,  YOLOv5 code (Ultralytics) used for inference and training
models/, utils/ ...
*.pt                  model weights
```

## Context and credits

Early project (2023) from my PhD on the automated handling of zebrafish embryos at ISIR
(Sorbonne University). It led to the real-time sorting system
**[On-Chip Sorting of Zebrafish Embryos](https://github.com/AliouneDiouf/On_Chip_Sorting_Zebrafish_Embryos)**.

The detection code is based on [Ultralytics YOLOv5](https://github.com/ultralytics/yolov5),
released under the GPL-3.0 licence, which this repository keeps. The web application
(`app.py`, `templates/`, `static/`) and the trained weights are mine.

## Author

**Alioune Badara Diouf** — R&D Engineer, Computer Vision & Embedded AI ·
[GitHub](https://github.com/AliouneDiouf) ·
[LinkedIn](https://www.linkedin.com/in/alioune-badara-diouf-019036120)
