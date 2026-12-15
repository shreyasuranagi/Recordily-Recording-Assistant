# Recordily — AI Browser Audio & Meeting Assistant

**Recordily** is a real-time, accent-aware AI recording assistant that captures, transcribes, summarizes, and analyzes any audio playing inside Google Chrome (Google Meet, Zoom, Microsoft Teams, YouTube, lectures, and podcasts). 

Built with a Chrome Extension frontend and a Python/Flask backend, it processes live audio streams using a model-agnostic speech-to-text architecture optimized for **Indian-accented English** and provides post-meeting NLP intelligence including summarization, semantic Q&A, sentiment tracking, and keyword analytics.

---

## Demo

*(Replace the line below with your dragged-and-drop video link — see instructions below)*
https://github.com/user-attachments/assets/your-demo-video-id

---

## Key Features

* **Universal Browser Audio Capture:** Captures tab audio directly from Chrome (`16 kHz` stream in `~3-second` chunks) over WebSockets without requiring virtual audio cables.
* **Accent-Aware & Model-Agnostic ASR:** Interchangeable OOP engine architecture supporting **Fine-Tuned Whisper (KingNish)**, standard **Whisper**, and **Vosk**—switchable via a single configuration parameter.
* **Automated Summarization:** Generates concise summaries of long meetings and lectures using **DistilBART**.
* **Interactive Transcript Q&A:** Enables semantic search and natural-language question answering over recorded sessions using **FAISS** vector indexing.
* **Live Analytics & Insights:** Tracks **VADER** sentiment scores, **YAKE** keyword extraction, words-per-minute (WPM), and dynamic word clouds—refreshing every `~5 seconds` during live sessions.
* **Session Dashboard & History:** Flask-backed web application with user authentication and SQLite storage to revisit transcripts, summaries, and analytics.

---

## Speech-to-Text Benchmark (Indian-Accented English)

Evaluated across **30 minutes** of Indian-accented English recordings (**Svarah** + **Mozilla Common Voice** datasets):

| Metric | Fine-Tuned Whisper | Google STT |
| :--- | :---: | :---: |
| **Word Error Rate (WER)** | **11.3%** | 15.0% |
| **Total Errors** *(Sub / Ins / Del)* | **334** | 507 |
| **Response Latency** | **~3s faster** | Baseline |

---

## System Architecture

```text
[Chrome Extension] ──(16 kHz Audio Chunks via WebSockets)──► [Python / Flask Backend]
                                                                    │
                 ┌──────────────────────────────────────────────────┼───────────────────┐
                 ▼                                                  ▼                   ▼
        [ASR Engine (OOP)]                                   [NLP Pipeline]      [SQLite Storage]
   (Fine-Tuned Whisper / Vosk)                         (DistilBART, FAISS, VADER, YAKE)
                 │                                                  │
                 └──────────────────► [Live Sidepanel & Web Dashboard] ◄────────────────┘
