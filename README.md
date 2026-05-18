
# Multi Candidate Interview Evaluation System

An AI powered interview evaluation platform that analyzes candidate interviews using speech recognition, Natural Language Processing, speaking speed analysis, and confidence scoring. The system is designed to automate interview assessment and compare multiple candidates based on communication quality and interview performance.

---

## Project Overview

This project aims to build an intelligent interview analysis system capable of evaluating interview recordings automatically. The system processes interview audio files, converts speech into text, analyzes fluency and communication patterns, and generates performance scores for multiple candidates.

The project combines concepts from:
- Speech Recognition
- Natural Language Processing
- Audio Analysis
- Confidence Evaluation
- Automated Candidate Scoring

---

## Features

- Speech to text transcription using Whisper
- Multi candidate interview evaluation
- Speaking speed analysis
- Filler word detection
- Sentiment analysis
- Confidence score generation
- NLP based communication analysis
- Automated final interview scoring
- Candidate ranking and comparison
- Performance visualization using graphs

---

## Technologies Used

### Programming Language
- Python

### AI and NLP Libraries
- Whisper
- NLTK
- TextBlob

### Audio Processing
- Librosa

### Data Visualization
- Matplotlib
- Pandas

### Development Platforms
- Google Colab
- Streamlit

---

## System Workflow

```text
Interview Audio Input
        ↓
Speech Recognition
        ↓
Transcript Generation
        ↓
NLP and Sentiment Analysis
        ↓
Speaking Speed Evaluation
        ↓
Fluency and Confidence Analysis
        ↓
Final Interview Score
        ↓
Candidate Comparison
```

---

## Project Architecture

### Input
- Interview audio files in MP3 or WAV format

### Processing Modules
1. Speech Recognition
2. Word Count Analysis
3. Speaking Speed Calculation
4. Filler Word Detection
5. Sentiment Analysis
6. Confidence Score Generation
7. Final Candidate Evaluation

### Output
- Candidate scores
- Interview feedback
- Candidate ranking
- Comparison charts

---

## Evaluation Parameters

| Parameter | Description |
|---|---|
| Speaking Speed | Evaluates words per minute |
| Fluency | Detects filler word usage |
| Sentiment | Measures positivity and confidence |
| Confidence Score | Combined behavioral score |
| Final Score | Overall interview performance |

---

## Formula Used

### Words Per Minute

\[
WPM = \frac{TotalWords}{Minutes}
\]

### Confidence Score

\[
ConfidenceScore = 0.3(Emotion) + 0.3(Fluency) + 0.2(Speed) + 0.2(Sentiment)
\]

### Final Interview Score

\[
FinalScore = 0.35(NLP) + 0.25(Emotion) + 0.20(Confidence) + 0.20(Speed)
\]

---

## Installation

Clone the repository:

```bash
git clone https://github.com/JanviSingh04/multi-candidate-interview-evaluation-system.git
```

Move into the project directory:

```bash
cd multi-candidate-interview-evaluation-system
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

### Run Streamlit Application

```bash
streamlit run app.py
```

---

## Sample Output

```text
Candidate Analysis Report

Candidate Name: candidate1.mp3

Words Per Minute: 132
Fluency Score: 84
Confidence Score: 81
Final Interview Score: 85

Feedback:
- Good communication skills
- Professional speaking pace
- Confident speaking style
```

---

## Future Improvements

- Real time interview analysis
- Facial emotion detection
- Webcam integration
- AI generated interview feedback
- Resume and job role matching
- HR dashboard
- Candidate report generation
- Cloud deployment
- Database integration

---

## Research Contribution

This project explores the use of Artificial Intelligence in interview assessment and automated hiring systems. It demonstrates how speech processing and NLP techniques can help evaluate candidate communication quality and confidence levels in a scalable and automated manner.

---

## Applications

- AI based hiring systems
- Mock interview platforms
- HR automation tools
- Recruitment analysis systems
- Candidate evaluation platforms

---

## Author

### Janvi Singh

AI and Software Development Enthusiast

GitHub:
https://github.com/JanviSingh04

---

## License

This project is licensed under the MIT License.
