SmartWatch AI: Live Stream Event Detection
===========================================

SmartWatch AI is a real-time CCTV monitoring agent. It captures frames from a live YouTube stream, sends them to a vision model for analysis, and triggers alerts when the requested event is detected.

Features
--------
- Live stream ingestion
- Event detection from natural-language prompts
- Frame-by-frame activity log and alert feed
- Configurable frame interval for cost control

Project Structure
-----------------
- cctv_monitor/ - Django project
- cctv_monitor/core/ - monitoring logic and API endpoints
- cctv_monitor/templates/ - UI
- cctv_monitor/static/ - styles

Requirements
------------
- Windows, macOS, or Linux
- Python 3.10+
- An OpenAI API key with available quota

Quick Start (Step by Step)
--------------------------
1) Create and activate a virtual environment

PowerShell:
```
python -m venv .venv
.venv\Scripts\Activate.ps1
```

2) Install dependencies
```
pip install django openai yt-dlp opencv-python python-dotenv
```

3) Create your .env file
```
copy .env.example .env
```
Then edit .env and set:
```
OPENAI_API_KEY=your_key_here
```

4) Run the server
```
python cctv_monitor/manage.py runserver
```

5) Open the app
Visit http://127.0.0.1:8000/ and click Monitor.

How to Use
----------
1) Paste a YouTube live URL in the form.
2) Enter an event prompt, for example:
   - Alert me when a person enters the room
   - Alert me when a phone is picked up from the table
   - Alert me when two people are in the frame
3) Click Monitor and watch the logs and alerts update.

Troubleshooting
---------------
- Missing OPENAI_API_KEY
  - Ensure .env is in the project root (next to README.md).
  - Restart the server after editing .env.

- Error 429 (insufficient quota)
  - Your API key has no remaining quota. Check billing and usage, or use a different key.

- Stream does not load
  - Some YouTube streams require a playable URL format. The server resolves this automatically, but live streams can still fail depending on availability.

Notes
-----
- This is a development server. Do not use it for production.
- Frame interval and model selection can be tuned in cctv_monitor/core/live.py.
