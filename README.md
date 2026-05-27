# License Plate Reader

A little project I built to automatically detect and read license plates from car photos. It uses OpenCV to find the plate in the image and EasyOCR to read the text on it.

---

## What it does

You give it a photo of a car, it finds the license plate, reads the number and draws a green box around it. That's basically it.

The way it works under the hood: it converts the image to grayscale, smooths out the noise, finds all the edges, then looks for a rectangle — which is almost always the plate. Once it has that cropped out, EasyOCR takes care of reading the text.

---

## Setup

You'll need Python 3 and these libraries:

```bash
pip install opencv-python numpy imutils easyocr matplotlib
```

---

## How to run it

Put your car image in the `images/` folder (the script looks for `car3.jpg` by default), then just run:

```bash
python main.py
```

A window will pop up showing the image with the plate highlighted and the recognized text written on it in red.

---

## Project files

```
├── images/
│   └── car3.jpg       # your input image goes here
├── faces.xml          # Haar Cascade for face detection (not used yet)
├── main.py            # the main script
└── README.md
```

---

## Honest limitations

- It works well when the plate is clearly visible and roughly facing the camera
- If the image is blurry or the plate is at a weird angle, it might struggle
- Only detects one plate per image for now

---

## Ideas for later

- Support video input / webcam
- Handle tilted plates with perspective correction
- Maybe use `faces.xml` to also detect the driver's face

---

Built with OpenCV, EasyOCR, and a lot of trial and error.
