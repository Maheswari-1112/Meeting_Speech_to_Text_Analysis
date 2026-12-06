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
1. Upload meeting audio or video.
2. Extract audio from video using FFmpeg.
3. Convert speech into text using Whisper.
4. Extract timestamped speech segments.
5. Generate an overall meeting summary.
6. Display important speech and discussion points.

## Key Features
- Audio-to-text transcription
- Video-to-audio conversion
- Timestamp extraction
- Meeting duration calculation
- Overall meeting summarization
- Important speech extraction
- Planned speaker diarization

## Speaker Identification
Speaker diarization will identify who speaks when in a meeting. This feature is planned using pyannote.audio and Hugging Face.

## Expected Outputs
- Complete meeting transcript
- Overall meeting summary
- Important discussion points
- Timestamped speech segments
- Meeting duration
- Speaker-wise discussion after diarization is implemented

## Installation

```bash
pip install -r requirements.txt
```

FFmpeg must also be available for video-to-audio conversion.

## Future Enhancements
- Speaker identification
- Speaker-wise summaries
- Automatic action-item extraction
- Meeting decision tracking
- Export reports as PDF or TXT

## Project Status
Currently under development.

## Author
Maheswari R  
B.Tech Artificial Intelligence and Data Science
