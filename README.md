# 🎙️ AI-Based Stuttering Detection and Speech Therapy Assistance System

An intelligent, deep learning-powered speech analysis platform designed to detect, classify, and analyze stuttering patterns while providing personalized speech therapy assistance.

The system combines **Wav2Vec2-based speech representation learning** with a **Bidirectional LSTM (BiLSTM) classifier** to identify different types of speech disfluencies. Beyond classification, it integrates automatic speech recognition, fluency assessment, transcript correction, and context-aware speech assistance into an interactive web application.

Built using **PyTorch, Hugging Face Transformers, Flask, and React**, the platform aims to make speech analysis more accessible through automated assessment and personalized feedback.

---

## ✨ Key Features

### 🎤 Speech Input and Processing
- Live microphone recording through the web interface.
- Upload pre-recorded audio files for analysis.
- Audio preprocessing and resampling to 16 kHz.
- Automatic speech-to-text transcription.

### 🧠 AI-Powered Stuttering Detection
- Wav2Vec2-based contextual audio feature extraction.
- BiLSTM-based multiclass speech classification.
- Detection of six speech categories.
- Prediction confidence scores for classification results.

### 📊 Speech Fluency Assessment
- Automated Stuttering Fluency Index (SFI) calculation.
- Analysis of stuttering frequency and speech patterns.
- Assessment using stutter rate, stutter frequency, prolongation duration, and phrase accuracy.
- Quantitative fluency feedback through an interactive dashboard.

### 💬 Personalized Speech Assistance
- Speech exercises based on detected disfluency patterns.
- Recommendations including diaphragmatic breathing, easy onset, controlled pausing, and pacing techniques.
- Transcript disfluency correction.
- Context-aware next-word suggestions to support smoother communication.

### 📱 Interactive Dashboard
- React-based user interface.
- Audio recording and upload functionality.
- Visual presentation of classification results and confidence scores.
- Speech fluency insights and personalized recommendations.
- Integrated speech analysis workflow.

---

## 🏗️ System Architecture

The application follows a modular speech-processing pipeline:

```text
             Speech Input
                   |
          +--------+--------+
          |                 |
     Live Recording     Audio Upload
          |                 |
          +--------+--------+
                   |
                   ▼
          Audio Preprocessing
          (16 kHz Resampling)
                   |
                   ▼
          Wav2Vec2 Feature
             Extraction
                   |
                   ▼
          BiLSTM Classifier
                   |
                   ▼
          Multiclass Prediction
                   |
          +--------+---------+
          |        |         |
          ▼        ▼         ▼
       Stutter  Confidence  Speech
        Type      Score    Analysis
          |        |         |
          +--------+---------+
                   |
          +--------+---------+
          |        |         |
          ▼        ▼         ▼
          SFI   Transcript  Therapy
        Analysis Correction Recommendations
          |        |         |
          +--------+---------+
                   |
                   ▼
          Next-Word Suggestions
                   |
                   ▼
          React Dashboard
```

---

## 🧠 Deep Learning Model Architecture

The core detection engine combines pretrained speech representations with sequential deep learning classification.

| Component | Implementation |
|---|---|
| Feature Extractor | Wav2Vec2 Base |
| Classification Model | Bidirectional LSTM (BiLSTM) |
| Deep Learning Framework | PyTorch |
| Optimizer | AdamW |
| Loss Function | CrossEntropyLoss |
| Input Sampling Rate | 16 kHz |

### Model Pipeline

1. **Audio Input:** Receives speech recordings and converts them into the required audio format.
2. **Feature Extraction:** Wav2Vec2 extracts contextual speech representations from the audio waveform.
3. **Sequence Learning:** BiLSTM processes the extracted representations to capture forward and backward temporal dependencies.
4. **Classification:** The classification layer predicts the corresponding speech category.
5. **Prediction Output:** Generates the predicted class and its associated confidence score.

---

## 🎯 Supported Speech Categories

The model identifies six speech categories:

| Class | Description |
|---|---|
| Normal | Fluent speech without detected stuttering |
| Block | Involuntary interruption or stoppage of speech |
| Sound Repetition | Repetition of individual speech sounds |
| Word Repetition | Repetition of complete words |
| Prolongation | Unusually extended speech sounds |
| Interjection | Use of fillers such as "um" and "uh" |

---

## 📂 Dataset and Preprocessing

**Dataset: SEP-28k**

SEP-28k is used for training and evaluating the multiclass stuttering detection model.

Key dataset characteristics:
- Speech recordings with timestamp-based annotations.
- Multiple stuttering disfluency categories.
- Annotated speech segments for model training and evaluation.
- Audio preprocessing to standardize input sampling rates.

**Preprocessing pipeline:**
- Audio loading and segmentation.
- Resampling to 16 kHz.
- Waveform preparation for Wav2Vec2.
- Feature extraction using pretrained representations.
- Label encoding for multiclass classification.

---

## 📈 Model Performance

The model achieved the following validation results:

| Evaluation Metric | Score |
|---|---:|
| Validation Accuracy | **80.25%** |
| Precision | **84.60%** |
| Recall | **92.24%** |
| F1-Score | **88.25%** |

These metrics represent the reported validation performance of the trained classification model.

---

## 📊 Stuttering Fluency Index (SFI)

The application incorporates a Stuttering Fluency Index to provide a quantitative representation of speech fluency.

The calculation considers four parameters:

| Parameter | Description |
|---|---|
| Stutter Rate (SR) | Rate of detected stuttering occurrences |
| Stutter Frequency (SF) | Frequency of disfluencies in speech |
| Prolongation Duration (PD) | Duration of prolonged speech sounds |
| Phrase Accuracy (PA) | Accuracy of speech at the phrase level |

The resulting SFI is presented as an overall fluency assessment.

*Note: SFI is an application-specific assessment measure and should not be interpreted as a clinically validated diagnostic score.*

---

## 💬 Personalized Speech Therapy Assistance

Based on detected speech patterns, the application provides targeted exercises to encourage improved speech fluency.

| Exercise | Purpose |
|---|---|
| Diaphragmatic Breathing | Encourages controlled breathing during speech |
| Easy Onset | Promotes gentle initiation of speech sounds |
| Slow Speech | Encourages a comfortable speaking pace |
| Controlled Pausing | Helps regulate speech rhythm |
| Pacing Techniques | Supports consistent speech timing |

These recommendations are intended as supportive exercises, not a replacement for assessment or treatment by a qualified speech-language therapist.

---

## ✍️ Transcript Disfluency Correction

The application identifies disfluencies in transcribed speech and provides a simplified transcript.

**Example**

Original transcript:

```text
I have w-want to-
```

Processed transcript:

```text
I have want to-
```

The correction feature aims to improve transcript readability while retaining the intended spoken message.

---

## 💡 Context-Aware Next-Word Suggestions

The application also provides contextual word suggestions to support speech continuation.

**Example predictions:**

```text
drink
sleep
eat
enjoy
breathe
```

These suggestions provide additional assistance when users experience difficulty continuing their speech.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Bootstrap, Axios |
| Backend | Flask, Python |
| Deep Learning | PyTorch |
| Speech Representation | Wav2Vec2 |
| Sequence Classification | BiLSTM |
| Model Libraries | Hugging Face Transformers |
| Audio Processing | Librosa, SoundFile, FFmpeg |
| Data Processing | NumPy, Pandas |

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.9+
- Node.js and npm
- Git
- FFmpeg

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/SpeechDetect.git

cd SpeechDetect
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**macOS / Linux:**

```bash
source venv/bin/activate
```

**Windows:**

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask server:

```bash
python app.py
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

### 4. Access the Application

Open the following URL in your browser:

```text
http://localhost:5173
```

---

## 🔮 Future Enhancements

- Fine-tuning Wav2Vec2 using larger and more diverse speech datasets.
- Multilingual stuttering detection and speech analysis.
- Personalized therapy plans based on individual speech patterns.
- Long-term speech fluency tracking and progress visualization.
- Integration with speech-language therapist dashboards.
- Secure user authentication and speech history management.
- Cloud deployment for scalable speech processing.
- Mobile application for accessible speech assistance.

---

## ⚠️ Disclaimer

This project is developed for educational and research purposes. Its predictions and recommendations are intended to provide supportive speech analysis and should not be considered medical diagnoses or substitutes for professional speech-language therapy.

---

## 👩‍💻 Author

**Rishika A S**

B.Tech Information Technology

**Areas of Interest:** Artificial Intelligence | Machine Learning | Deep Learning | Speech Processing | Full-Stack Development

---

⭐ If you find this project interesting, consider giving the repository a star!


