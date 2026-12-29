# AI Real-time Gym Coach

A web app that watches your workout through the webcam, counts reps, checks your form and coaches you by voice.

**[Try the live app](https://ai-realtime-gym-coach-web-99bjfqkijdwnbmmwx7sdqs.streamlit.app/)**

## Features

- Real-time pose detection with MediaPipe
- Rep and set counting for squats, push-ups, biceps curls, shoulder press and lunges
- Form feedback based on joint angles and body position
- Spoken coaching cues (Groq `openai/gpt-oss-120b` and gTTS)
- Workout history for each username (SQLite)

## Tech stack

Python, Streamlit, streamlit-webrtc, MediaPipe, OpenCV, Groq, gTTS, SQLite

## How it works

1. The browser sends webcam video to the app.
2. MediaPipe finds body landmarks in each frame.
3. An exercise detector calculates joint angles and counts reps.
4. When something needs saying, the language model writes a short cue and gTTS speaks it.

## Run locally

Use Python 3.12.

```bash
git clone https://github.com/moditarushi/AI-Realtime-GYM-Coach-Web.git
cd AI-Realtime-GYM-Coach-Web
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file with your Groq key:

```
GROQ_API_KEY=your_key_here
```

Then start the app:

```bash
streamlit run main.py
```

## Tips

Keep the body parts used in your exercise fully visible to the camera.

## Author

Tarushi Modi: [LinkedIn](https://www.linkedin.com/in/tarushimodi1/) · [GitHub](https://github.com/moditarushi)
