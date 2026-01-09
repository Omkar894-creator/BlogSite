# AI-Narrated Blogging Platform

A feature-rich, full-stack blogging application built with **Flask**, featuring a professional content management system and integrated **AI-driven Text-to-Speech (TTS)** for enhanced accessibility.

---

## Key Features

### Full-Stack Blog Engine
* **User Authentication:** Secure registration, login, and session management using `Flask-Login` and `Werkzeug` hashing.
* **Admin Dashboard:** Dedicated administrative privileges for creating, editing, and deleting posts.
* **Rich Text Editor:** Integrated `CKEditor` allowing for formatted, professional blog content.
* **Engagement System:** A dynamic commenting system with unique Gravatar support for user profiles.

### Accessibility & Audio
* **Text-to-Speech (TTS):** Integrated **gTTS (Google Text-to-Speech)** to narrate entire blog posts automatically.
* **Smart Audio Controls:** Custom JavaScript interface allowing users to adjust **playback speed** (0.5x to 2.0x) and **volume** in real-time.
* **In-Memory Processing:** Audio is processed using `BytesIO` and `Pydub` to ensure no temporary files clutter the server.

---

## Technical Stack

* **Backend:** Python, Flask, SQLAlchemy (SQLite)
* **Frontend:** HTML5, Bootstrap 5, JavaScript (Async/Fetch API)
* **Audio Engines:** Google TTS, FFmpeg, Pydub
* **Forms:** Flask-WTF, WTForms

---

## Installation & Setup

### 1. Prerequisites
Ensure you have **FFmpeg** installed on your system (required for audio processing).

### 2. Clone the Repository
```bash
git clone [https://github.com/Omkar894-creator/BlogSite.git](https://github.com/Omkar894-creator/BlogSite.git)
cd BlogSite

---

## Configure Environment

python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

---

## Setup Configuration

FLASK_KEY=your_secret_key_here

---

## Run the application

python main.py
