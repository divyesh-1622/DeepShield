# DeepShield

A privacy-first agent that catches deepfakes in live video calls.
Built for the CyberPeace Foundation ISR Innovation Hackathon (Shaastra 2027, IIT Madras), track: Agentic AI Tools.

## The problem
Real-time face-swap and voice-clone tools are being used for video-call fraud.
In 2024, a deepfaked video conference led to a roughly $25M loss at engineering firm Arup in Hong Kong.
Passive deepfake classifiers struggle with compressed call video, so we combine them with an active test.

## How it works
1. **Capture:** a browser extension detects a Google Meet call and samples a frame every 5 to 10 seconds.
2. **Detect:** a local server scores each frame with a pretrained deepfake detector.
3. **Challenge:** when risk rises, the agent asks the caller to turn their head to a full profile. Face landmarks (MediaPipe) check whether the face stays stable.
4. **Decide:** an orchestrator combines the signals into Low / Uncertain / High risk, with plain-language advice (for example, "verify via a number you already know").

## Privacy by design
- Frames are processed in memory only and never written to disk.
- Everything runs on the user's own machine (localhost); no call data is sent to the cloud.
- A visible "scanning" indicator is shown during analysis.

## Project structure
| Folder | Role |
|---|---|
| `extension/` | Capture, overlay, risk meter |
| `server/` | FastAPI `/scan` endpoint and detector |
| `liveness/` | Head-turn challenge (MediaPipe) |
| `orchestrator/` | Decision rules, advice, evaluation |

See `INTERFACES.md` for the data contract between components.

## Setup

### 1. Extension (Chrome or Edge)
1. Open `chrome://extensions` (or `edge://extensions`).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the `extension/` folder.
4. Open a Google Meet call. After changing any extension file, click the refresh icon on the extension card and reload the Meet tab.

### 2. Server (Python 3.12)
cd server
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn app:app --port 8000

Open `http://127.0.0.1:8000/docs` to check that it runs. The first start downloads the detector model.

### 3. Orchestrator tests
cd orchestrator
python test_agent.py

## Status
In development, last updated Dec 5. Hackathon prototype for Google Meet only. Detector accuracy on heavily compressed video is limited, so results are reported as a calibrated risk level, not a certainty.

## Roadmap
Teams/Zoom support, audio deepfake detection, lip-sync checks, in-browser inference.

## Team
| Name | Role |
|---|---|
| Divyesh V | Role 4: Orchestrator, evaluation and pitch |