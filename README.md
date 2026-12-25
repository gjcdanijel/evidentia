# Evidentia

**Automatic student attendance based on real-time face recognition, running entirely on a Raspberry Pi 4.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi%204-A22846?logo=raspberrypi&logoColor=white)

<p align="center">
  <img src="docs/images/live-recognition.png" alt="Live camera view with a recognized face and name label" width="440">
</p>

Taking attendance by hand is slow, and a signature on a sheet of paper proves very little, since anyone can sign for an absent colleague. Evidentia replaces the sheet with a camera. It recognizes registered students as they appear in the frame and records their arrival, with nothing for them to sign or tap.

I designed and built the whole system as my graduation thesis: the recognition pipeline, backend, database, web interface and deployment on the device. It runs on the CPU, without a graphics card, cloud service or internet connection.

> The source code is private. This repository describes how the system works; the code and a demo are available on request.

## What it does

- **Recognizes faces live** and draws a labelled box around each one in the browser.
- **Records attendance automatically** while a session is active, at most once per person per day.
- **Separates lectures from exams.** A lecture records everyone it recognizes. An exam tracks only the students selected in advance.
- **Registers new faces from the live view.** Click an unknown face, enter the details and link it to a student.
- **Exports to CSV**, with a layout suited to the session type.
- **Works offline.** The Pi creates its own Wi-Fi hotspot and starts the application on boot.

## How recognition works

A single frame is not reliable enough to decide that someone was present. A face can disappear for a moment, be matched to the wrong person, or belong to someone just walking past. The key part of the system is therefore what happens *after* a face is recognized: it is tracked over time and confirmed only once the result is stable.

```mermaid
flowchart TD
    A["Frame, scaled to half size"] --> B["Detect faces (HOG) and<br/>encode each as a 128-d vector"]
    B --> C["Compare with known faces:<br/>distance below 0.5 gives a name,<br/>otherwise Unknown"]
    C --> D["Drop cut-off faces<br/>and duplicate detections"]
    D --> E["Match to an existing track<br/>and vote on identity across frames"]
    E --> F{"In frame for<br/>at least 0.75 s?"}
    F -- no --> G["Keep tracking"]
    F -- yes --> H["Record attendance if the face is<br/>known and a session is active"]
```

| Decision | Reason |
|---|---|
| HOG detector instead of a CNN | Less accurate, but light enough for a CPU without a GPU |
| Distance threshold of 0.5 | Stricter than the 0.6 commonly used with dlib, so fewer false matches at the cost of more missed ones |
| Voting across frames | One wrong match does not change a person's identity |
| 0.75 s minimum presence | Filters out people who only pass through the frame |
| 3 s track timeout | Clears faces that have left without losing those that disappear briefly |

Encodings come from dlib's pre-trained ResNet model, used through the `face_recognition` library. I did not train the model myself. My part is the pipeline and tracking logic around it.

## Architecture

Recognition is far slower than the camera, so capture, recognition and streaming run in separate threads. That way a slow recognition pass does not hold up the live picture.

```mermaid
flowchart LR
    CAM[Camera] --> T1
    subgraph PI[Raspberry Pi 4]
        T1[Capture thread<br/>~30 FPS] --> S[(Shared state<br/>guarded by locks)]
        S <--> T2[Recognition thread<br/>~1-2 passes/s]
        S --> T3[Streaming thread<br/>~15 FPS]
        T2 --> DB[(MySQL)]
        API[REST API] <--> DB
    end
    T3 -- WebSocket --> WEB[React app<br/>in the browser]
    WEB <-- HTTP --> API
```

- **WebSocket** carries what changes constantly: video frames and face positions.
- **REST** handles actions on request: login, students, sessions and export.
- **Known encodings are cached in memory**, so recognition does not query the database for every frame.
- **Attendance is written in a separate short-lived thread**, so the database does not hold up the next frame.
- **Access requires login.** Data routes and the video stream both check the session, passwords are stored as hashes, and secrets are kept in environment variables.

### Data model

```mermaid
erDiagram
    persons ||--o{ face_encodings : has
    persons ||--o{ attendance : has
    persons |o--o{ students : "linked to"
    students ||--o{ session_students : "listed in"
    sessions ||--o{ session_students : includes

    persons {
        int id PK
        varchar name UK
        varchar face_image_path
        timestamp created_at
    }
    face_encodings {
        int id PK
        int person_id FK
        longblob encoding
    }
    attendance {
        int id PK
        int person_id FK
        date date
        time arrived_at
    }
    students {
        int id PK
        varchar name
        varchar student_number UK
        int person_id FK
        timestamp created_at
    }
    sessions {
        int id PK
        varchar name
        enum type "lecture or exam"
        timestamp created_at
    }
    session_students {
        int id PK
        int session_id FK
        int student_id FK
        boolean checked_in
        datetime checked_in_at
    }
```

A student can exist without a linked face, so lists can be prepared before anyone stands in front of the camera. Duplicates are blocked twice: in the application, and by a unique key on person and date in the database.

## Interface

The interface is in Serbian and has three tabs.

**Overview** (*Pregled*): live camera, current detections and today's attendance.

![Overview tab](docs/images/overview.png)

**Students** (*Studenti*): add, edit and remove students.

![Students tab](docs/images/students.png)

**Attendance** (*Prisutnost*): create and open sessions, follow check-ins and export to CSV.

![Attendance tab](docs/images/attendance.png)

| Registering a face | New session: type | New session: exam students |
|:---:|:---:|:---:|
| <img src="docs/images/register-face.png" alt="Face registration dialog" width="250"> | <img src="docs/images/new-session-type.png" alt="Choosing between a lecture and an exam" width="270"> | <img src="docs/images/new-session-students.png" alt="Selecting students for an exam" width="270"> |

## Tech stack

| Area | Technologies |
|---|---|
| Computer vision | face_recognition, dlib, OpenCV, NumPy |
| Backend | Python, Flask, flask-sock |
| Frontend | React 19, Vite |
| Database | MySQL |
| Device | Raspberry Pi 4, Picamera2 / libcamera |

## Limitations

Evidentia is a working system, not a finished commercial product.

- **No liveness detection.** The system cannot tell a real face from a photograph of one.
- **Accuracy depends on lighting and angle.** I tuned the thresholds by observing the system in use and have not measured accuracy on a benchmark dataset.
- **One classroom, one device.** There is no synchronization between multiple units.
- **Lecture attendance is stored per day.** Two lectures on the same day share one record per person.

The next steps would be liveness detection, support for several classrooms and integration with existing student information systems.

## About

**Danijel Gajić**, graduation thesis, July 2026  
*Development of a System for Automatic Student Attendance Using Face Recognition*  
