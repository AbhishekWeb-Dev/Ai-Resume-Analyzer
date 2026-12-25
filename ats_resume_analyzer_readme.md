# ATS Resume Analyzer 📄🤖

A Google Colab-based tool that parses PDF resumes using **PyPDF2** and evaluates them with **Google's Gemini 2.5 Flash** model (`google-genai`) to generate structured, ATS-friendly feedback in JSON format.

## ✨ Features

- **PDF Upload & Text Extraction:** Upload any PDF resume directly in Google Colab and extract text across all pages using `PyPDF2`.
- **AI-Powered ATS Analysis:** Uses `gemini-2.5-flash` to act as an Applicant Tracking System (ATS) reviewer.
- **Structured JSON Output:** Returns a clean JSON evaluation containing:
  - `ats score` (0–100)
  - `summary`
  - `strengths`
  - `weaknesses`

## 🛠️ Tech Stack

- **Python 3**
- **Google Colab** (notebook runtime, file uploads, and Colab Secrets)
- **PyPDF2** (PDF parsing)
- **Google GenAI SDK (`google-genai`)** (Gemini API integration)

## 📋 Prerequisites

1. A [Google Account](https://accounts.google.com/) to run Google Colab.
2. A **Gemini API Key** from [Google AI Studio](https://aistudio.google.com/).
3. A resume file in **PDF** format.

## 🚀 Getting Started

1. **Open the notebook in Google Colab**
   - Upload the `.ipynb` file from this repository to [Google Colab](https://colab.research.google.com/).

2. **Add your Gemini API Key to Colab Secrets**
   - Click the **Key icon (Secrets)** in the left sidebar of Google Colab.
   - Add a new secret with the exact name:
     ```text
     Google_gemini_api_key
     ```
   - Paste your Gemini API key as the value and enable **Notebook access**.

3. **Run the notebook cells in order**
   - Install dependencies (`PyPDF2` and `google-genai`).
   - Upload your PDF resume when prompted by `files.upload()`.
   - Run the extraction and `analyze_resume()` cells to view the JSON report.

## 📦 Example Output

```json
{
  "ats score": 82,
  "summary": "Well-structured software engineering resume with clear experience and relevant technical skills.",
  "strengths": [
    "Clear section headings and reverse-chronological work history",
    "Quantified achievements demonstrating impact"
  ],
  "weaknesses": [
    "Could include more role-specific keywords for target job descriptions",
    "Consider adding links to live projects or a GitHub portfolio"
  ]
}
```

## 📝 Notes

- The notebook currently includes `%pip install openai PyPDF2` from initial setup, though the analysis runs solely on **`google-genai`** (`gemini-2.5-flash`). You can safely remove `openai` if you want a lighter install.
- Because the script relies on `google.colab.files` and `google.colab.userdata`, it is intended to run in **Google Colab**. To run it locally, replace `files.upload()` with a local file path and `userdata.get(...)` with `os.environ.get(...)`.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).