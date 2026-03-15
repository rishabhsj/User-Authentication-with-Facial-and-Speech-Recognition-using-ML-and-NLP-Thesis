# 🔐 User Authentication with Facial & Speech Recognition

> **MSc Final Project** — University of Hertfordshire  
> MSc Artificial Intelligence and Robotics  
> **Author:** Rishabh Jain | **Supervisor:** Grigorios Skaltsas | **Year:** 2021

---

## 📌 Overview

A biometric user authentication system that combines **facial recognition**, **speech recognition**, and **eye detection** using Machine Learning (ML) and Natural Language Processing (NLP). The system provides a secure, interactive, and easy-to-use authentication mechanism with a graphical user interface powered by voice commands.

---

## 🎯 Aim

To build a user authentication system that enforces **facial and speech recognition** using ML and NLP techniques — providing stronger security than traditional methods like passwords, PINs, and OTPs.

---

## ⚙️ How It Works

The system has three core functions accessible via an admin GUI:

### ➕ Add User
1. Admin enters the new user's name
2. The system checks for duplicates in the database
3. **Haar Cascade** detects the user's frontal face and eyes in real time
4. The **FaceNet pretrained model** generates a 128-dimensional facial encoding vector
5. Triplet loss compares the encoding to validate identity
6. The user speaks their name/word **3 times** — audio is recorded as `.wav` files
7. **40-dimensional MFCC + delta features** are extracted and parsed to the **GMM model**
8. The facial encoding (`.pickle`) and voice model (`.gmm`) are saved to the database

### ✅ Recognize User
1. User speaks their name/word — compared against `.gmm` models using MFCC features
2. If voice is recognised, the system then captures the user's face
3. **FaceNet + Haar Cascade** verifies face and eyes
4. If both name matches (audio + face), the user is authenticated
5. System displays: *"Door Unlocked! Welcome [Name]"* with date and time

### 🗑️ Delete User
1. User speaks their name for audio-based identity verification
2. Admin enters the name of the user to be removed
3. If input name and detected audio name match, the user is deleted from the database

---

## 🧠 Algorithms & Techniques

| Component | Algorithm / Model |
|---|---|
| Face Detection & Eye Detection | Haar Cascade Classifier (Viola-Jones, 2001) |
| Facial Recognition | FaceNet (Keras-OpenFace pretrained, VGGFace2 dataset, ~99.65% accuracy) |
| Face Encoding | 128-dimensional embedding vector + Triplet Loss |
| Speech Feature Extraction | MFCC (Mel Frequency Cepstral Coefficients) + Delta MFCC |
| Speech Recognition | Gaussian Mixture Model (GMM) |
| GUI | Tkinter + Pyttsx3 (voice commands) |

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.6-3776AB?style=flat&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1.5.0-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-2.2.4-D00000?style=flat&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.1.2-5C3EE8?style=flat&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.16.4-013243?style=flat&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0.19.2-F7931E?style=flat&logo=scikit-learn&logoColor=white)

**IDE:** PyCharm 2021.1.2

---

## 📦 Python Dependencies

```
ipython==7.13.0
Keras==2.2.4
Keras-Preprocessing==1.1.0
numpy==1.16.4
opencv-python==4.1.2.30
pandas==1.1.5
pickleshare==0.7.5
Pillow==8.3.1
PyAudio==0.2.11
PyQt5==5.15.4
python-speech-features==0.6
pyttsx3==2.90
scikit-learn==0.19.2
scipy==1.1.0
SpeechRecognition==3.8.1
tensorflow==1.5.0
tkhtmlview==0.1.0.post1
Wave==0.0.2
```

Install all dependencies:

```bash
pip install -r requirements.txt
```

---

## 💻 System Requirements

| Specification | Details |
|---|---|
| OS | Windows 10 (64-bit) |
| RAM | 12 GB |
| Processor | Intel Core i7-9750H (9th Gen, 2.60 GHz) |
| GPU | Nvidia GeForce GTX 1660 Ti — 12GB |
| Python | 3.6 |

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/rishabhsj/User_Authentication_Using_Facial-Speech_Recognition.git
cd User_Authentication_Using_Facial-Speech_Recognition

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the pretrained FaceNet model
# Place model.h5 in /facenet_model directory
# Source: https://github.com/davidsandberg/facenet

# 4. Run the application
python main.py
```

---

## 📁 Project Structure

```
├── facenet_model/
│   └── model.h5               # Pretrained FaceNet model
├── face_database/
│   └── *.pickle               # Stored facial encodings
├── voice_database/
│   └── *.gmm                  # Stored GMM voice models
├── haarcascades/
│   ├── haarcascade_frontalface_default.xml
│   └── haarcascade_eye.xml
├── main.py                    # Entry point — Admin GUI
├── add_user.py                # Add user function
├── recognize_user.py          # Recognize user function
├── delete_user.py             # Delete user function
├── face_recognition.py        # FaceNet + Haar Cascade
├── speech_recognition.py      # MFCC + GMM
├── gui_admin.py               # Admin interface (Tkinter)
├── gui_user.py                # User interface (Tkinter)
└── requirements.txt
```

---

## 📊 Research Context

This project was developed after reviewing **15+ research papers** on biometric authentication. Key findings that informed design decisions:

- **Viola-Jones Haar Cascade** showed the highest precision among face detection algorithms (Dang & Sharma, 2017)
- **MFCC + GMM** achieved ~95% accuracy for multimodal biometrics (Kartik et al., 2008)
- **FaceNet** (Schroff et al., 2015) provides unified, efficient face embeddings at just 128 bytes per face
- Combining face + speech recognition significantly reduces false authentication compared to single-modality systems

---

## 🔬 Key Concepts

<details>
<summary><b>Haar Cascade Classifier</b></summary>

A machine learning method proposed by Viola and Jones (2001) that uses cascade functions trained on positive/negative images to detect features. Haar features compute pixel intensity differences across rectangular regions of a detection window. Used here for frontal face and eye detection.

</details>

<details>
<summary><b>FaceNet & Triplet Loss</b></summary>

FaceNet maps face images to a 128-dimensional Euclidean space where distances directly correspond to face similarity. Triplet loss minimises the distance between an anchor and positive (same person) sample while maximising the distance to a negative (different person) sample.

</details>

<details>
<summary><b>Gaussian Mixture Model (GMM)</b></summary>

A probabilistic model used here for speech recognition. Speech features are represented as vectors in an n-dimensional space, and GMM models the distribution of those feature vectors. Works as an Expectation-Maximization (EM) clustering algorithm trained on 40-dimensional MFCC + delta features.

</details>

<details>
<summary><b>MFCC — Mel Frequency Cepstral Coefficients</b></summary>

The most effective speech feature extraction technique, based on human auditory perception. The audio signal is divided into short frames, and 40 MFCC coefficients plus delta features are extracted to form a compact feature vector parsed into the GMM model.

</details>

---

## ⚖️ Ethical & Legal Considerations

- All facial and speech data was collected from open-source archives or self-generated — no copyright issues
- Compliant with **UK Data Protection Act 2018 (GDPR)**
- No third-party data sharing
- System can be used without bias across all age groups

---

## 🔮 Future Work

- Replace GMM with a deep learning model (CNN/RNN) for higher speech recognition accuracy
- Add liveness detection to prevent spoofing attacks (photo/video replay)
- Extend to mobile platforms (Android/iOS)
- Integrate with hardware (e.g., Raspberry Pi) for physical door access control
- Support multi-user simultaneous recognition

---

## 📚 References

Key papers referenced in this project:

- Schroff, F., Kalenichenko, D. & Philbin, J. (2015). *FaceNet: A unified embedding for face recognition and clustering.* CVPR.
- Dang, K. & Sharma, S. (2017). *Review and comparison of face detection algorithms.* IEEE Confluence.
- Shanthakumar, H.C. (2021). *Performance Evolution of Face and Speech Recognition using DTCWT and MFCC.* TURCOMAT.
- Kartik, P., Prasad, R.V. & Prasanna, S.M. (2008). *Noise robust multimodal biometric person authentication.* IEEE India Conference.
- Navratil, J., Chaudhari, U.V. & Maes, S.H. (2000). *A speech biometrics system with multi-grained speaker modeling.*

---

## 👨‍💻 Author

**Rishabh Jain**  
MSc Artificial Intelligence and Robotics — University of Hertfordshire  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rishabhsj23)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/rishabhsj)

---

*Submitted in partial fulfilment of MSc requirements — August 27, 2021*
