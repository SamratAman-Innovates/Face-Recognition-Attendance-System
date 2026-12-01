# 🎓 FaceAttend – AI-Based Attendance System Using Face Recognition

**FaceAttend** is an AI-powered attendance management system that automatically identifies students through facial recognition and records their attendance with date and time.

The system uses computer vision and deep learning to detect and recognize registered students through a webcam. It provides an administrator dashboard to manage student registrations, monitor live attendance, view records, and generate attendance reports.

The application runs locally without paid APIs or cloud-based AI services.

---

## 👨‍💻 Project Team

| Team Member | Registration Number |
|---|---|
| Aman Raj | 12526499 |
| Mahesh Yadav | 12404901 |

**Project Title:** FaceAttend – AI-Based Attendance System Using Face Recognition

---

## 🚀 Key Features

- **Admin Authentication:** Password-protected administrator access.
- **Student Registration:** Register students with their ID, name, class and facial information.
- **AI Face Detection:** Detect faces using OpenCV Haar Cascade.
- **Face Recognition:** Recognize registered students using the FaceNet deep learning model.
- **512-D Face Embeddings:** Convert facial features into numerical representations.
- **Duplicate Face Detection:** Prevent registration of an already registered face, with authorized admin override.
- **Live Attendance:** Recognize students through a webcam.
- **Automatic Attendance:** Record attendance with date and time.
- **Duplicate Attendance Prevention:** Prevent the same student from being marked present more than once per day.
- **Unknown Face Detection:** Identify faces that do not match registered students.
- **Admin Dashboard:** Display attendance statistics, present/absent counts and attendance percentages.
- **Attendance Records:** Filter records by student, class and date.
- **CSV Export:** Download attendance records and reports.
- **Local Database:** Store student details, face embeddings and attendance records using SQLite.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language and backend logic |
| Streamlit | Web application interface and admin dashboard |
| OpenCV | Webcam access, image processing and face detection |
| Haar Cascade | Face detection |
| FaceNet (InceptionResnetV1) | Deep learning-based face representation |
| facenet-pytorch | FaceNet model implementation |
| PyTorch | Deep learning model execution |
| NumPy | Numerical operations and vector processing |
| Scikit-learn | Similarity calculations and machine learning utilities |
| Cosine Similarity | Comparing facial embeddings |
| SQLite | Database management |
| Pandas | Data processing, attendance analysis and reports |
| Git | Version control |
| GitHub | Source code repository |

---

## 📁 Project Folder Structure

```text
ai_attendance/
│
├── app.py
│
├── config.json
├── requirements.txt
├── README.md
├── run.bat
├── .gitignore
│
├── .streamlit/
│   ├── config.toml
│   └── secrets.toml
│
├── core/
│   ├── config.py
│   ├── camera.py
│   ├── face_detection.py
│   ├── preprocessing.py
│   ├── embeddings.py
│   ├── recognition.py
│   ├── database.py
│   ├── attendance.py
│   └── visualize.py
│
├── ui/
│   ├── styles.py
│   ├── resources.py
│   ├── dashboard.py
│   ├── registration.py
│   ├── live_attendance.py
│   ├── records.py
│   └── reports.py
│
├── tests/
│   └── test_core.py
│
└── data/
    ├── attendance.db
    ├── faces/
    └── exports/
```

*Note: The data directory and database files are created automatically when required. Local secrets and personal student data should not be uploaded to GitHub.*

---

## ⚙️ How FaceAttend Works

The system follows a face registration and live attendance workflow.

### 1. Student Registration

1. Administrator logs into the application.
2. Student details such as student ID, name and class are entered.
3. The webcam captures facial samples.
4. OpenCV Haar Cascade detects the face.
5. Image preprocessing crops, aligns and resizes the face.
6. FaceNet generates a 512-dimensional facial embedding.
7. The system compares the new embedding with existing registered embeddings to detect duplicates.
8. After successful verification, student information and facial embeddings are stored in SQLite.

### 2. Live Face Recognition and Attendance

1. The camera captures a live video frame.
2. OpenCV detects faces in the frame.
3. The detected face is cropped and preprocessed.
4. FaceNet generates a 512-dimensional embedding.
5. The recognition module compares it with registered face embeddings using cosine similarity.
6. The best match is checked against the similarity threshold and matching margin.
7. The student must be recognized for the configured number of consecutive frames.
8. The attendance module checks whether attendance has already been recorded for that student on the current date.
9. If attendance is not already marked, a new attendance record is inserted into SQLite.
10. The dashboard and attendance records display the updated information.

### Face Recognition Pipeline

```text
Webcam Frame
     |
     v
OpenCV Haar Cascade
(Face Detection)
     |
     v
Face Preprocessing
(Crop, Alignment, Resize)
     |
     v
FaceNet / InceptionResnetV1
     |
     v
512-D Face Embedding
     |
     v
Cosine Similarity Matching
     |
     v
Threshold + Margin Verification
     |
     v
Consecutive Frame Confirmation
     |
     v
SQLite Database
     |
     v
Attendance Marked
     |
     v
Admin Dashboard and Reports
```

---

## 🧠 Face Recognition Details

FaceAttend uses the **InceptionResnetV1 model pretrained on VGGFace2**, implemented through the facenet-pytorch library.

The model converts a detected face into a 512-dimensional numerical vector called a facial embedding.

The recognition module compares the newly generated embedding against stored student embeddings using cosine similarity.

Cosine similarity is calculated using:

\[
\text{Similarity}(A,B)=
\frac{A\cdot B}{\|A\|\|B\|}
\]

Where:

- A represents the captured face embedding.
- B represents a registered face embedding.
- A higher similarity score generally indicates more similar facial representations.

The system also uses a similarity threshold and a minimum matching margin to reduce incorrect matches.

### Attendance Reliability

- Recognition must be confirmed across consecutive frames.
- Unknown faces are not marked present.
- A student cannot receive multiple attendance records for the same date.
- SQLite enforces this using a unique constraint on `(student_id, date)`.

---

## 🗂️ Main Application Modules

| Module | Responsibility |
|---|---|
| `app.py` | Main Streamlit application, admin authentication and navigation |
| `core/config.py` | Loads application configuration |
| `core/camera.py` | Webcam opening, reading and releasing |
| `core/face_detection.py` | Face detection using Haar Cascade |
| `core/preprocessing.py` | Face cropping, alignment, resizing and normalization |
| `core/embeddings.py` | FaceNet embedding generation |
| `core/recognition.py` | Face matching and unknown face detection |
| `core/database.py` | SQLite database operations |
| `core/attendance.py` | Attendance marking and statistics |
| `core/visualize.py` | Drawing face boxes and labels |
| `ui/dashboard.py` | Attendance dashboard and analytics |
| `ui/registration.py` | Student registration and duplicate face checking |
| `ui/live_attendance.py` | Live face recognition and attendance |
| `ui/records.py` | Attendance records and CSV export |
| `ui/reports.py` | Attendance reports and summaries |
| `ui/resources.py` | Cached face detection and FaceNet resources |
| `tests/test_core.py` | Core application tests |

---

## 💻 Installation and Setup

### Prerequisites

- Python 3.10 or Python 3.11 (64-bit recommended).
- Visual Studio Code.
- Webcam.
- Internet connection for the first download of pretrained FaceNet weights.

### Step 1: Clone the repository

```bash
git clone https://github.com/SamratAman-Innovates/Face-Recognition-Attendance-System.git
```

### Step 2: Open the project folder

```bash
cd Face-Recognition-Attendance-System
```

### Step 3: Create a virtual environment

```bash
python -m venv venv
```

### Step 4: Activate the virtual environment

Windows PowerShell:

```powershell
venv\Scripts\activate
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### Step 5: Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 6: Configure administrator password

Create `.streamlit/secrets.toml` for local development:

```toml
[admin]
password = "YourStrongPasswordHere"
```

Use your own strong password. Do not commit this file to GitHub.

### Step 7: Run the application

```bash
streamlit run app.py
```

Open the application in your browser:

```text
http://localhost:8501
```

---

## 🧪 Testing the Application

The following functional tests can be performed:

1. **Admin Login:** Verify that the administrator can log in using the configured password.
2. **Student Registration:** Register a student with their ID, name and class.
3. **Face Detection:** Verify that the webcam detects the student's face.
4. **Face Recognition:** Check whether the system recognizes registered students.
5. **Duplicate Registration:** Attempt to register an existing face again and verify that duplicate detection works.
6. **Live Attendance:** Start the camera and verify automatic attendance marking.
7. **Duplicate Attendance:** Show the same registered face again and verify that attendance is not recorded twice on the same day.
8. **Unknown Face:** Show an unregistered face and verify that it is not marked present.
9. **Multiple Faces:** Test recognition with multiple people in the camera frame.
10. **Attendance Records:** Filter attendance records and download CSV files.
11. **Dashboard and Reports:** Verify attendance statistics and generated reports.
12. **Camera Error Handling:** Test camera access when the camera is unavailable or occupied.

### Run Unit Tests

```bash
python -m unittest discover tests -v
```

---

## ⚙️ Configuration

The `config.json` file controls important recognition and camera settings.

| Configuration | Description |
|---|---|
| `similarity_threshold` | Minimum cosine similarity required for a match |
| `min_margin` | Minimum difference required between the best and second-best match |
| `confirm_frames` | Number of consecutive recognition confirmations |
| `process_every_n_frames` | Number of frames between face recognition operations |
| `camera_index` | Camera device index |
| `registration_samples` | Number of face samples collected during registration |
| `min_samples` | Minimum required registration samples |
| `blur_threshold` | Image blur quality threshold |

Default recognition settings include a similarity threshold of 0.65, minimum margin of 0.03 and three consecutive confirmation frames.

---

## 🔐 Security and Privacy

- The application provides password-protected administrator access.
- Administrator credentials should be stored securely and never committed to the public repository.
- Student face images, embeddings and attendance databases should remain private.
- Obtain appropriate consent before collecting or processing facial data.
- Access to student information should be restricted to authorized administrators.
- Face recognition should be treated as an attendance assistance mechanism, not as the sole proof of physical presence.

---

## ⚠️ Limitations

- Face detection works best with frontal faces and sufficient lighting.
- Recognition accuracy may vary with camera quality, facial expressions, lighting and head position.
- FaceNet model weights require an initial download unless already cached.
- The local webcam implementation is designed to run on the machine hosting the application.
- A cloud-hosted version requires browser-based camera capture and suitable persistent database storage.

---

## 🔮 Future Enhancements

- Browser-based webcam support for remote access.
- Cloud deployment and persistent database integration.
- Multiple administrator accounts and role-based access.
- Multiple institutions or organization support.
- Improved face detection and recognition under different lighting conditions.
- Advanced attendance analytics and visualization.
- Additional security and anti-spoofing mechanisms.

---

## 📌 Project Information

**Project Name:** FaceAttend – AI-Based Attendance System Using Face Recognition

**Team Members:**
- Aman Raj – 12526499
- Mahesh Yadav – 12404901

**GitHub Repository:**

https://github.com/SamratAman-Innovates/Face-Recognition-Attendance-System

**Developed Using:** Python, Streamlit, OpenCV, FaceNet, PyTorch, SQLite, NumPy, Pandas and Scikit-learn.

---

*FaceAttend aims to make attendance management smarter, faster and more efficient through artificial intelligence and computer vision.*
