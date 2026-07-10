<div align="center">

<img src="https://i.ibb.co/YTYGn5qV/logo.png" alt="SnapClass Logo" width="120"/>

# 🎓 SnapClass Attendance System

### AI-Powered Smart Classroom Attendance using Face Recognition, Voice Recognition & QR Enrollment

<p>
An intelligent attendance management system that enables teachers to take attendance effortlessly using <strong>Face Recognition</strong>, <strong>Voice Recognition</strong>, and <strong>QR-based Enrollment</strong>, powered by <strong>Streamlit</strong> and <strong>Supabase</strong>.
</p>



<p>

<img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>

<img src="https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>

<img src="https://img.shields.io/badge/Supabase-Database-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white"/>

<img src="https://img.shields.io/badge/Face%20Recognition-AI-blueviolet?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Voice%20Recognition-AI-orange?style=for-the-badge"/>

</p>

</div>

---

# 🚀 Live Demo

🔗 **Application:** https://snapclass-system-attendance.streamlit.app/

---

# 📖 Overview

**SnapClass** is an AI-assisted attendance management system built for educational institutions. It streamlines classroom attendance through facial recognition and speaker recognition while providing seamless student enrollment via QR codes, subject codes, or shareable links.

Teachers can create and manage subjects, conduct attendance using classroom images or recorded audio, review AI predictions before saving, and monitor attendance records. Students can securely log in using FaceID, optionally enroll their voice profile, join subjects, and track their attendance history.

---

# ✨ Key Features

## 👨‍🏫 Teacher Features

* Secure teacher registration and login
* Create and manage subjects
* Share enrollment via:

  * Subject Code
  * Shareable Link
  * QR Code
* Capture or upload classroom photos
* Record classroom audio for attendance
* AI-assisted face recognition attendance
* AI-assisted voice recognition attendance
* Review attendance before saving
* View attendance records and history

---

## 👨‍🎓 Student Features

* FaceID-based login
* New student profile registration
* Optional voice enrollment
* Join subjects using:

  * Subject Code
  * QR Code
  * Shared Link
* View enrolled subjects
* Track attendance summary

---

# 🛠 Tech Stack

| Category           | Technologies                                |
| ------------------ | ------------------------------------------- |
| Frontend           | Streamlit                                   |
| Backend            | Python                                      |
| Database           | Supabase                                    |
| Face Recognition   | dlib, face_recognition_models, scikit-learn |
| Voice Recognition  | Resemblyzer, librosa                        |
| Data Processing    | pandas, numpy                               |
| Authentication     | bcrypt                                      |
| QR Code Generation | segno                                       |

---

# 📂 Project Structure

```text
SnapClass-attendance-system/
│
├── app.py
├── requirements.txt
│
├── src/
│   ├── components/
│   │   ├── dialog_add_photo.py
│   │   ├── dialog_attendance_results.py
│   │   ├── dialog_auto_enroll.py
│   │   ├── dialog_create_subject.py
│   │   ├── dialog_enroll.py
│   │   ├── dialog_share_subject.py
│   │   ├── dialog_voice_attendance.py
│   │   ├── header.py
│   │   └── subject_card.py
│   │
│   ├── database/
│   │   ├── config.py
│   │   └── db.py
│   │
│   ├── pipelines/
│   │   ├── face_pipeline.py
│   │   └── voice_pipeline.py
│   │
│   ├── screens/
│   │   ├── home_screen.py
│   │   ├── student_screen.py
│   │   └── teacher_screen.py
│   │
│   └── ui/
│       └── base_layout.py
│
└── .streamlit/
    └── secrets.toml
```

---

# ⚙️ Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/14nirmal/SnapClass-attendance-system.git

cd SnapClass-attendance-system
```

---

## 2️⃣ Create a Virtual Environment

```bash
python -m venv .venv
```

### Windows

```bash
.venv\Scripts\activate
```

### macOS / Linux

```bash
source .venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Configure Supabase Secrets

Create:

```text
.streamlit/secrets.toml
```

Add:

```toml
SUPABASE_URL = "your-supabase-url"
SUPABASE_KEY = "your-supabase-key"
```

The Supabase client is initialized from:

```text
src/database/config.py
```

---

## 5️⃣ Run the Application

```bash
streamlit run app.py
```

---

# 🔄 Application Workflow

## 👨‍🏫 Teacher Workflow

1. Register or log in.
2. Create a subject.
3. Share the subject via code, QR, or link.
4. Capture or upload classroom photos.
5. Record classroom audio.
6. AI detects students using face and voice recognition.
7. Review detected attendance.
8. Save attendance records.
9. View attendance history.

---

## 👨‍🎓 Student Workflow

1. Open the Student Portal.
2. Log in using FaceID.
3. Register if not recognized.
4. Optionally enroll a voice profile.
5. Join subjects using code, QR, or link.
6. Monitor attendance records and enrolled subjects.

---


# 👨‍💻 Developed By

**Nirmal Patel**

⭐ If you found this project useful, consider giving it a **Star** on GitHub!
