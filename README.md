ATS Resume Analyzer 📄🤖

An AI-powered ATS Resume Analyzer built with Python, PyPDF2, and Google Gemini 2.5 Flash (google-genai). It extracts text from PDF resumes and evaluates them from the perspective of an Applicant Tracking System (ATS), returning structured feedback in JSON format.

✨ Features

PDF Text Extraction: Parses single- and multi-page PDF resumes using PyPDF2.

AI-Powered ATS Analysis: Uses Google's gemini-2.5-flash model to review resume quality, structure, and keyword alignment.

Structured JSON Output: Returns clean, machine-readable JSON containing:

ats score (0–100)

summary

strengths

weaknesses

Flexible Execution: Run directly in Google Colab or locally inside a Python virtual environment.

🛠️ Tech Stack

Language: Python 3.9+

AI Model & SDK: Google Gemini (gemini-2.5-flash) via google-genai

PDF Parsing: PyPDF2

Environment: Google Colab / Jupyter Notebook

📋 Prerequisites

Before running this project, make sure you have:

Python 3.9 or higher installed (for local setup).

A Google Account (for Google Colab and Google AI Studio).

A Gemini API Key from Google AI Studio.

A resume file in PDF format.

🚀 Option 1: Run on Google Colab (Recommended & Fastest)

The notebook is pre-configured to work natively on Google Colab using google.colab.files and google.colab.userdata.

Open the Notebook in Colab
Click the Open In Colab badge at the top of this README, or open:
https://colab.research.google.com/github/AbhishekWeb-Dev/Ai-Resume-Analyzer/blob/main/Ai_Resume_Analyzer%20(1).ipynb

Add Your Gemini API Key to Colab Secrets

Click the Key icon (Secrets) in the left sidebar of Google Colab.

Click Add new secret.

Set the Name to:

Google_gemini_api_key


Paste your Gemini API key into the Value field.

Toggle Notebook access to ON.

Run the Notebook

Run the cells sequentially (Runtime → Run all or cell by cell).

When prompted by files.upload(), select and upload your PDF resume.

View the structured JSON analysis printed in the final cell.

💻 Option 2: Run Locally (Virtual Environment Setup)

If you want to run this project on your own machine using Jupyter Notebook or VS Code:

1. Clone the Repository

git clone https://github.com/AbhishekWeb-Dev/Ai-Resume-Analyzer.git
cd Ai-Resume-Analyzer


2. Create and Activate a Virtual Environment

On Windows (PowerShell / CMD):

python -m venv venv
venv\Scripts\activate


On macOS / Linux:

python3 -m venv venv
source venv/bin/activate


3. Install Dependencies

With the virtual environment activated, upgrade pip and install the required packages:

python -m pip install --upgrade pip
pip install google-genai PyPDF2 jupyter python-dotenv


(Optional) Save your environment's dependencies to requirements.txt:

pip freeze > requirements.txt


4. Configure Your API Key

Create a .env file in the root directory of the project:

Google_gemini_api_key=your_actual_gemini_api_key_here


5. Update Colab-Specific Cells for Local Use

Because google.colab only works in Google Colab, make these two quick changes when running locally:

Replace the file upload cell with the path to your local PDF:

file_name = "path/to/your_resume.pdf"


Replace userdata.get(...) with environment variables:

import os
from dotenv import load_dotenv
from google import genai

load_dotenv()
client = genai.Client(api_key=os.getenv("Google_gemini_api_key"))


6. Launch & Run the Notebook

jupyter notebook


Open Ai_Resume_Analyzer (1).ipynb in your browser (or open it in VS Code and select your venv Python kernel), then run all cells.

📦 Example Output

{
  "ats score": 82,
  "summary": "Well-structured software engineering resume with clear experience and relevant technical skills.",
  "strengths": [
    "Clear section headings and reverse-chronological work history",
    "Quantified achievements demonstrating measurable impact"
  ],
  "weaknesses": [
    "Could include more role-specific keywords for target job descriptions",
    "Consider adding links to live projects or a GitHub portfolio"
  ]
}


📁 Project Structure

Ai-Resume-Analyzer/
├── Ai_Resume_Analyzer (1).ipynb   # Main notebook for PDF extraction & Gemini analysis
├── README.md                      # Project documentation
├── .env                           # Local API key (do not commit!)
└── venv/                          # Python virtual environment (do not commit!)


🔒 Security Best Practices

Never commit your API key to GitHub.

Create a .gitignore file with the following entries before pushing changes:

venv/
.env
__pycache__/
.ipynb_checkpoints/
*.pdf


📝 Notes

The original notebook includes %pip install openai PyPDF2 from initial setup, though the analysis runs exclusively on google-genai (gemini-2.5-flash). You can safely remove openai to keep your environment lightweight.

👤 Author

Abhishek — @AbhishekWeb-Dev

📄 License

This project is open source and available under the MIT License.
