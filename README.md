# Evidentia

**Automated student attendance using real-time face recognition.**
Runs entirely on a single Raspberry Pi 4 — no internet required.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![dlib](https://img.shields.io/badge/dlib-008000)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white)

---

## Overview

**Evidentia** is a face-recognition attendance system built as a graduation
thesis project. It replaces slow, easily-falsified manual roll-calls and paper
sign-in sheets with a contactless process: a camera observes the room, faces are
recognized in real time, and attendance is recorded automatically —
reliably and securely.

The whole system — camera capture, recognition, database and web interface —
runs on a single **Raspberry Pi 4**. In production the device becomes its own
**Wi-Fi hotspot**, so a lecturer simply connects a phone or laptop and opens the
app in a browser. No cloud, no external server, no internet connection needed.

> This repository presents the project at a high level. Screenshots, diagrams,
> a demo of the recognition pipeline and the full source code are **available on
> request** — the application source is kept private.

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
        ┌──────────────┐        Wi-Fi hotspot        ┌────────────────┐
        │    Camera     │  ───►  Raspberry Pi 4  ◄───  │    Browser      │
        │  (live feed)  │        (all-in-one)          │ (phone/laptop)  │
        └──────────────┘                              └────────────────┘

  Three layers:   capture ──► recognition ──► presentation

  Runs as three parallel threads so nothing blocks:
    • camera loop        (~30 FPS)   grabs frames
    • recognition loop   (~1–2 FPS)  detects + encodes + matches
    • streaming loop     (~15 FPS)   pushes frames to the browser
```

- **Backend:** Python + Flask (multi-threaded), WebSocket streaming, REST API.
- **Frontend:** React + Vite single-page application.
- **Database:** MySQL.
- **Vision:** face_recognition / dlib (HOG detector + ResNet embeddings), OpenCV, NumPy.

---

## Data model

Attendance data is stored in six related MySQL tables:

- **persons** — every known individual and their reference image path.
- **face_encodings** — the 128-dimensional embeddings linked to a person.
- **students** — student records (name, index number), optionally linked to a person.
- **sessions** — lecture or exam sessions.
- **attendance** — one confirmed presence per person per day.
- **session_students** — the many-to-many link between exams and their students.

---

## Tech stack

| Area            | Technologies                                        |
|-----------------|-----------------------------------------------------|
| Backend         | Python, Flask, flask-sock (WebSocket), REST         |
| Frontend        | React, Vite                                         |
| Database        | MySQL                                               |
| Computer vision | face_recognition, dlib, OpenCV, NumPy               |
| Hardware        | Raspberry Pi 4 + camera, Wi-Fi hotspot (offline)    |

---

## Demo & source

A short demonstration of the recognition pipeline, screenshots of the
application and additional technical details are **available on request**.
The full source code (backend, frontend and deployment) is private.

---

## About

Developed as a graduation thesis:
*"Development of a system for automatic student attendance using face recognition."*
