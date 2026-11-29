# Text Summarizer

An AI-powered text summarization application built using **Python, FastAPI, and the T5 Transformer model**. It takes lengthy text as input and generates a shorter, meaningful summary while preserving the key information.

## Overview

The Text Summarizer project uses Natural Language Processing (NLP) and Transformer-based deep learning to simplify long pieces of text.

It helps users quickly understand lengthy content by automatically extracting and generating concise summaries.

## Features

- **AI-Powered Summarization:** Generates concise summaries using the T5 transformer model.
- **Natural Language Processing:** Understands textual context and identifies important information.
- **FastAPI Backend:** Provides a lightweight and efficient API for text summarization.
- **Fast Processing:** Converts lengthy text into shorter, readable summaries.
- **REST API:** Makes summarization functionality accessible through API endpoints.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| FastAPI | Backend API framework |
| T5 Transformer | Text summarization model |
| Hugging Face Transformers | Model loading and inference |
| PyTorch | Deep learning framework |
| Uvicorn | ASGI server |

## How It Works

1. User provides a paragraph or lengthy text.
2. The application receives the input through the FastAPI backend.
3. The text is preprocessed and passed to the T5 model.
4. The transformer model understands the input and generates a concise summary.
5. The generated summary is returned to the user.

## Project Structure

```text
TextSummarizer/
│
├── main.py
├── requirements.txt
├── README.md
└── ...
```

*The structure above is illustrative. Update it to match your actual project files.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd TextSummarizer
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

If your FastAPI entry point is `main.py` and your application instance is named `app`:

```bash
uvicorn main:app --reload
```

### 5. Open the API Documentation

Visit:

```text
http://127.0.0.1:8000/docs
```

You can explore and test the available API endpoints using the interactive Swagger documentation.

## Applications

- Summarizing lengthy articles and documents.
- Quickly understanding research material.
- Simplifying educational content.
- Extracting key information from large text passages.
- Improving reading and information-processing efficiency.

## Future Improvements

- Add a user-friendly web interface.
- Support PDF and DOCX document summarization.
- Provide multiple summary lengths.
- Improve model inference speed.
- Deploy the application to a cloud platform.

## Author

**Kartik Naik**

Computer Science & Technology Student  
Interested in Artificial Intelligence, Machine Learning, Python, and Software Development.

---

⭐ If you find this project useful, consider giving the repository a star!
