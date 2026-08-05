# Polyglot Minutes

Polyglot Minutes is an AI-powered meeting transcription and summarization application. It uses OpenAI Whisper to convert multilingual meeting audio into text, generate concise summaries, and identify action items with priority levels.

## Features

- Transcribes audio recordings using OpenAI Whisper
- Supports multilingual audio, including English, Hindi, and Hinglish
- Generates short and detailed meeting summaries
- Extracts action items automatically
- Assigns High, Medium, or Low priority to action items
- Provides a simple and responsive web interface
- Exposes REST API endpoints using FastAPI

## Technologies Used

- Python
- FastAPI
- OpenAI Whisper
- PyTorch
- Uvicorn
- HTML, CSS, and JavaScript

## Project Structure

```text
polyglot-minutes/
├── index.html          # Frontend interface
├── main.py             # FastAPI backend
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/polyglot-minutes.git
cd polyglot-minutes
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS or Linux:

```bash
source venv/bin/activate
```

### 3. Install the dependencies

```bash
pip install -r requirements.txt
```

The Whisper model is downloaded automatically the first time the application runs. The initial setup may take a few minutes.

## Running the Application

### 1. Start the backend

```bash
python main.py
```

The API server will be available at:

```text
http://localhost:8001
```

Interactive API documentation is available at:

```text
http://localhost:8001/docs
```

### 2. Start the frontend

Open another terminal in the project directory and run:

```bash
python -m http.server 8080
```

Then open the following address in your browser:

```text
http://localhost:8080/index.html
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/transcribe` | Converts an uploaded audio file into text |
| `POST` | `/actions` | Extracts action items from a transcript |
| `POST` | `/notes` | Transcribes audio and returns summaries and action items |
| `GET` | `/health` | Checks whether the API is running |

## How to Use

1. Start the backend and frontend servers.
2. Open the web interface in your browser.
3. Upload a supported meeting audio file.
4. Click the processing button.
5. View the transcript, meeting summary, and prioritized action items.

## Important Notes

- Do not upload the `venv`, `__pycache__`, `.DS_Store`, or `__MACOSX` folders to GitHub.
- A separate Whisper model file is not required because the application downloads the configured `small` model automatically.
- Audio processing time depends on the recording length and computer performance.
- FFmpeg may be required by Whisper to process audio files.

## Future Improvements

- Speaker identification
- Export summaries as PDF or text files
- User authentication and meeting history
- Additional language support
- Cloud deployment
- Improved action-item detection

## License

This project is intended for educational and demonstration purposes.

## Author

Developed by Akshaya G.
