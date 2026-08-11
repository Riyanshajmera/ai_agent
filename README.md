# AI Career Assistant

AI Career Assistant is a Streamlit-based web app that provides career guidance, placement advice, interview question generation, and resume analysis using the Hugging Face Inference API.

## Features

- Career assistant dashboard with AI chat interaction
- Career roadmap generation for a specific career goal
- Placement chance prediction based on CGPA and skills
- Interview question generator for a selected technology
- ATS-style resume analysis from uploaded PDF/TXT resumes and a job description

## Project Structure

```
ai_agent/
├── ai_agent.py          # Main Streamlit application script
├── requirements.txt     # Python package dependencies
├── .env                 # Environment variables file for HF_TOKEN
└── .git/                # Git repository metadata
```

### Important files

- `ai_agent.py`: Contains the full Streamlit UI and app logic.
- `requirements.txt`: Lists required Python libraries.
- `.env`: Optional local file used to store the Hugging Face API key (`HF_TOKEN`).

## Prerequisites

- Python installed on your system
- Internet access for the Hugging Face Inference API
- A Hugging Face API token

## Setup Instructions

1. Open a terminal in the `ai_agent` folder.
2. Create and activate a Python virtual environment.

### Create a virtual environment

On Windows:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Or with Command Prompt:

```cmd
python -m venv venv
venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

## Environment Variables

The app requires a Hugging Face API token using the `HF_TOKEN` environment variable.

Create a `.env` file in the `ai_agent` folder with:

```env
HF_TOKEN=your_huggingface_api_token_here
```

> Do not commit real API tokens to version control.

## Run the project locally

From the `ai_agent` folder, run:

```bash
streamlit run ai_agent.py
```

Then open the URL shown in the terminal (usually `http://localhost:8501`).

## Notes

- The app uses `meta-llama/Llama-3.1-8B-Instruct` through the Hugging Face Inference API.
- Resume analysis accepts PDF and plain text resume uploads.
- The placement predictor uses simple CGPA rules and supplements advice with the model.

## Troubleshooting

- If the app displays `HF_TOKEN missing`, verify the `.env` file exists and contains a valid `HF_TOKEN`.
- If dependency installation fails, confirm you are using a supported Python interpreter and that `pip` is up to date.
- If the Streamlit app does not launch, ensure no other process is occupying port `8501` or specify another port with:

```bash
streamlit run ai_agent.py --server.port 8502
```

- If the Hugging Face API request fails, check your internet connection and confirm your token is valid and has API access.
