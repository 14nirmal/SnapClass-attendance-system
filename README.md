<div align="center">
  <img src="https://i.ibb.co/YTYGn5qV/logo.png" alt="SnapClass logo" width="110" />

  <h1>SnapClass Attendance System</h1>

  <p>
    AI-assisted classroom attendance with face recognition, voice recognition,
    QR enrollment, and Supabase-backed records.
  </p>

  <p>
    <img alt="Python" src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
    <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
    <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Database-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  </p>
</div>

## Overview

SnapClass is a Streamlit application that helps teachers manage classes and mark attendance using AI-assisted face and voice recognition. Students can register with FaceID, optionally add a voice profile, enroll in subjects, and track their attendance. Teachers can create subjects, share class join links or QR codes, take attendance from classroom photos or audio, and review records before saving.

## Features

- Teacher registration and secure password login
- Student FaceID login and profile creation
- Optional voice enrollment for students
- Subject creation and class management
- Student enrollment by subject code, shared link, or QR code
- Face attendance from captured or uploaded classroom photos
- Voice attendance from recorded classroom audio
- Attendance review before saving records
- Teacher attendance records dashboard
- Student subject list and attendance summary

## Tech Stack

| Area | Tools |
| --- | --- |
| App framework | Streamlit |
| Database | Supabase |
| Face recognition | dlib, `face_recognition_models`, scikit-learn |
| Voice recognition | Resemblyzer, librosa |
| Data handling | pandas, numpy |
| QR codes | segno |
| Authentication | bcrypt |

## Project Structure

```text
snapclass/
|-- app.py
|-- requirements.txt
|-- src/
|   |-- components/
|   |   |-- dialog_add_photo.py
|   |   |-- dialog_attendance_results.py
|   |   |-- dialog_auto_enroll.py
|   |   |-- dialog_create_subject.py
|   |   |-- dialog_enroll.py
|   |   |-- dialog_share_subject.py
|   |   |-- dialog_voice_attendance.py
|   |   |-- header.py
|   |   |-- subject_card.py
|   |-- database/
|   |   |-- config.py
|   |   |-- db.py
|   |-- pipelines/
|   |   |-- face_pipeline.py
|   |   |-- voice_pipeline.py
|   |-- screens/
|   |   |-- home_screen.py
|   |   |-- student_screen.py
|   |   |-- teacher_screen.py
|   |-- ui/
|       |-- base_layout.py
```

## Getting Started

### 1. Clone The Repository

```bash
git clone https://github.com/14nirmal/SnapClass-attendance-system.git
cd SnapClass-attendance-system
```

### 2. Create A Virtual Environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Secrets

Create `.streamlit/secrets.toml`:

```toml
SUPABASE_URL = "your-supabase-url"
SUPABASE_KEY = "your-supabase-anon-or-service-key"
```

The Supabase client is initialized in `src/database/config.py`.

### 5. Run The App

```bash
streamlit run app.py
```

## Supabase Schema

The app expects these tables.

### `teachers`

| Column | Purpose |
| --- | --- |
| `teacher_id` | Primary key |
| `username` | Teacher login username |
| `password` | Hashed password |
| `name` | Teacher name |

### `students`

| Column | Purpose |
| --- | --- |
| `student_id` | Primary key |
| `name` | Student name |
| `face_embedding` | Stored face embedding |
| `voice_embedding` | Optional stored voice embedding |

### `subjects`

| Column | Purpose |
| --- | --- |
| `subject_id` | Primary key |
| `subject_code` | Join/share code |
| `name` | Subject name |
| `section` | Class section |
| `teacher_id` | Owner teacher ID |

### `subject_students`

| Column | Purpose |
| --- | --- |
| `subject_id` | Subject ID |
| `student_id` | Student ID |

### `attendance_logs`

| Column | Purpose |
| --- | --- |
| `student_id` | Student ID |
| `subject_id` | Subject ID |
| `timestamp` | Attendance session time |
| `is_present` | Present/absent status |

## Application Flow

### Teacher

1. Register or log in as a teacher.
2. Create subjects from the Manage Subjects tab.
3. Share subject codes, links, or QR codes with students.
4. Capture or upload classroom photos for face attendance.
5. Record classroom audio for voice attendance.
6. Review detected attendance before saving.
7. View attendance records from the Attendance Records tab.

### Student

1. Open the Student Portal.
2. Log in using FaceID.
3. Create a new profile if the face is not recognized.
4. Optionally record a voice sample during registration.
5. Enroll in subjects manually or through a shared join link.
6. View enrolled subjects and attendance stats.
