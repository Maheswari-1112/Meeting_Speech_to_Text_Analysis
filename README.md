# Meeting Speech-to-Text and Intelligent Meeting Analysis

## Project Overview
An AI-based project that converts meeting audio and video recordings into text and extracts useful information such as meeting summaries, important discussions, timestamps and outcomes.

## Objectives
- Convert meeting audio into text using OpenAI Whisper.
- Extract start and end timestamps.
- Calculate meeting duration.
- Generate an overall meeting summary.
- Identify important speech and discussion points.
- Extend the project with speaker identification and speaker-wise analysis.

## Technologies Used
- Python
- Google Colab
- OpenAI Whisper
- FFmpeg
- Sumy
- NLTK

## Project Workflow

1.Upload a meeting audio or video file.
2.Extract audio from video files when required.
3.Transcribe speech using Whisper.
4.Calculate meeting duration.
5.Generate an extractive meeting summary.
6.Display speech segments with timestamps.
7.Save the results as a text report.

## Key Features
- Audio-to-text transcription
- Video-to-audio conversion
- Timestamp extraction
- Meeting duration calculation
- Overall meeting summarization
- Important speech extraction

 #output

Full meeting transcript
Meeting summary
Meeting duration
Timestamped speech
Downloadable text report


## Installation

```bash
pip install -r requirements.txt
```

FFmpeg must also be available for video-to-audio conversion.

Note

The summary uses extractive summarization. Speaker identification and speaker-wise analysis are not included in the current version.

## Project Screenshots

### Meeting Transcript
![Meeting Transcript](meeting_transcript.png)

### Meeting Summary
![Meeting Summary](meeting_summary.png)

### Timestamped Speech
![Timestamped Speech](timestamped_speech.png)


## Author
Maheswari R  
B.Tech Artificial Intelligence and Data Science
