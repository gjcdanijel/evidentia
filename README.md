<p align="center">
  <img src="docs/images/logo.png" alt="Evidentia" width="360">
</p>

<h1 align="center">Evidentia</h1>

<p align="center">
  <b>Automated student attendance using real-time face recognition.</b><br>
  Runs entirely on a single Raspberry Pi 4 — no internet required.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/dlib-008000" alt="dlib">
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white" alt="Raspberry Pi">
</p>

---

## Overview

**Evidentia** is a face-recognition attendance system built as a graduation
thesis project. It replaces slow, easily-falsified manual roll-calls and paper
sign-in sheets with a contactless process: a camera observes the room, faces are
recognized in real time, and attendance is recorded automatically.

The whole system — camera capture, recognition, database and web interface —
runs on a single **Raspberry Pi 4**. In production the device becomes its own
**Wi-Fi hotspot**, so a lecturer simply connects a phone or laptop and opens the
app in a browser. No cloud, no external server, no internet connection needed.

> This repository is a **portfolio showcase**. It documents the system and
> includes a small standalone demo of the core recognition pipeline. The full
> application source (Flask backend, React frontend, deployment) is kept private.

---

## Screenshots

<p align="center">
  <img src="docs/images/dashboard.png" alt="Live dashboard" width="800"><br>
  <i>Overview tab — live camera, daily summary and real-time detections.</i>
</p>

<p align="center">
  <img src="docs/images/students.png" alt="Students" width="400">
  <img src="docs/images/attendance.png" alt="Attendance sessions" width="400"><br>
  <i>Students tab (left) and Attendance / sessions tab (right).</i>
</p>

---

## Key features

- **Real-time recognition** — detects and identifies faces from a live camera feed.
- **Automatic attendance** — presence is logged without signatures or manual entry.
- **Two session types** — *lectures* (open: anyone recognized is logged) and
  *exams* (closed: only a pre-selected list of students is tracked).
- **Face registration** — add a student, then link their face in two steps.
- **CSV export** — attendance records export cleanly for spreadsheets.
- **Standalone operation** — the Pi runs as a Wi-Fi hotspot; works fully offline.
- **Single-page web UI** — three tabs (Overview, Students, Attendance), no reloads.

---

## How recognition works

The recognition pipeline mirrors what the demo script illustrates:

1. **Detection (HOG).** Each frame is scanned to locate faces using a
   Histogram of Oriented Gradients detector — a fast, classical computer-vision method.
2. **Encoding (128-d vector).** Every detected face is passed through a
   pre-trained deep neural network that produces a 128-number embedding
   describing its features.
3. **Matching (distance threshold).** The embedding is compared to known faces
   using Euclidean distance. Below a threshold of **0.5** the face is recognized;
   otherwise it is marked *Unknown*.
4. **Stability (tracking).** To avoid false hits, detections are tracked across
   frames: duplicate boxes are removed, identity is decided by voting over
   several frames, and presence is confirmed only after a short dwell time.

*Is it AI?* Yes — the recognition step uses a deep neural network (a pre-trained
model), while detection uses a classical HOG method.

---

## Architecture

```
        ┌──────────────┐        Wi-Fi hotspot        ┌───────────────┐
        │   Camera      │  ───►  Raspberry Pi 4  ◄───  │  Browser       │
        │  (live feed)  │        (all-in-one)          │ (phone/laptop) │
        └──────────────┘                              └───────────────┘

  Three layers:   capture ──► recognition ──► presentation
  Runs as three parallel threads so nothing blocks:
    • camera loop        (~30 FPS)   grabs frames
    • recognition loop   (~1–2 FPS)  detects + encodes + matches
    • streaming loop      (~15 FPS)  pushes frames to the browser
```

- **Backend:** Python + Flask (multi-threaded), WebSocket streaming, REST API.
- **Frontend:** React + Vite single-page application.
- **Database:** MySQL.
- **Vision:** face_recognition / dlib (HOG detector + ResNet embeddings), OpenCV, NumPy.

---

## Database schema

Six related tables store people, their face encodings, students, sessions and
attendance records.

<p align="center">
  <img src="docs/images/er-diagram.png" alt="ER diagram" width="760">
</p>

---

## Demo

A minimal, standalone script that demonstrates the core recognition pipeline
(HOG detection → 128-d encoding → distance matching) — independent of the full
application.

```bash
cd demo
pip install -r requirements.txt

# put one reference photo per person in demo/known/ (e.g. ana.jpg, marko.jpg)
python face_recognition_demo.py --known known --source 0        # webcam
python face_recognition_demo.py --known known --source photo.jpg # single image
```

See [`demo/face_recognition_demo.py`](demo/face_recognition_demo.py).

---

## Tech stack

| Area        | Technologies                                              |
|-------------|-----------------------------------------------------------|
| Backend     | Python, Flask, flask-sock (WebSocket), REST               |
| Frontend    | React, Vite                                               |
| Database    | MySQL                                                      |
| Computer vision | face_recognition, dlib, OpenCV, NumPy                 |
| Hardware    | Raspberry Pi 4 + camera, Wi-Fi hotspot (offline)          |

---

## About

Developed as a graduation thesis:
*"Development of a system for automatic student attendance using face recognition."*

The full source code is private; this repository is intended to present the
project, its design and results.
