# 🔍 PromptLens — AI Prompt Extraction Platform

> Transform image-based AI prompts into clean, structured,
> and reusable text without manually transcribing screenshots.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/Status-MVP_Development-orange?style=flat-square)

---

## 📌 Overview

PromptLens is a full-stack AI prompt extraction platform
designed to extract, classify, clean, and optimize
AI image-generation prompts embedded within screenshots.

The application combines Optical Character Recognition (OCR),
rule-based text classification, asynchronous background
processing, and deterministic prompt processing to transform
image-based prompts into reusable text.

The core extraction pipeline operates without relying on
paid LLM APIs.


## 📸 Application Screenshots

### Image Upload

![Upload Screen](docs/screenshots/home.png)

### Asynchronous Processing

![Processing Screen](docs/screenshots/processing.png)

### Prompt Extraction Result

![Result Screen](docs/screenshots/result.png)

### Extraction History

![History Screen](docs/screenshots/history.png)


## 🎬 Project Demo

![PromptLens Demo](docs/screenshots/prompt-extract-demo.gif)


## 🎯 Problem Statement

AI-generated content is increasingly shared across platforms
such as Instagram, Pinterest, and other social media platforms.

Many creators publish their image-generation prompts as
screenshots rather than selectable text.

This creates several challenges:

- Prompts cannot be copied directly from images.
- Manual transcription is time-consuming.
- Traditional OCR extracts irrelevant text alongside prompts.
- Screenshots may contain watermarks, captions, promotional
  text, and unrelated visual content.
- Extracted text often requires manual cleaning.

PromptLens aims to simplify this process through an
automated prompt extraction and processing pipeline.

## 💡 Solution

Users can upload a screenshot containing an AI-generated
prompt, and PromptLens automatically:

1. Uploads and stores the image.
2. Extracts text using PaddleOCR.
3. Identifies whether the extracted text contains an
   AI image-generation prompt.
4. Removes irrelevant text and OCR noise.
5. Cleans and optimizes the detected prompt.
6. Displays the processed result for easy copying.
7. Maintains a history of previous extractions.

## ✨ Key Features

- Image upload with preview and validation.
- OCR-powered text extraction using PaddleOCR.
- Asynchronous background processing with Celery and Redis.
- Rule-based AI prompt classification.
- Weighted keyword-based classification and confidence scoring.
- Automated prompt cleaning and noise removal.
- Rule-based prompt optimization.
- Cloudinary-based image storage.
- PostgreSQL-backed extraction persistence.
- Processing status tracking through API polling.
- Extraction history and previous result retrieval.
- Copy-to-clipboard functionality.
- Responsive React and TypeScript frontend.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[React + TypeScript Frontend] --> B[Django REST API]
    B --> C[Cloudinary Image Storage]
    B --> D[(PostgreSQL)]
    B --> E[Redis Message Broker]
    E --> F[Celery Worker]
    C --> F
    F --> G[PaddleOCR]
    G --> H[Prompt Classifier]
    H --> I{Prompt Detected?}
    I -->|Yes| J[Prompt Cleaner]
    J --> K[Prompt Optimizer]
    K --> D
    I -->|No| D
    A -->|Status Polling| B
```

## ⚙️ Processing Pipeline

```text
Image Upload
    ↓
Image Validation
    ↓
Cloudinary Storage
    ↓
Asynchronous Task Queue
    ↓
PaddleOCR Text Extraction
    ↓
Rule-Based Prompt Classification
    ↓
Prompt Cleaning
    ↓
Prompt Optimization
    ↓
Database Persistence
    ↓
Result Display
```

## 🧠 Prompt Classification Engine

PromptLens uses a deterministic, rule-based classification
engine to distinguish AI image-generation prompts from
ordinary extracted text.

The classifier evaluates signals such as:

- Photography and camera terminology.
- Lighting and composition keywords.
- Artistic styles and rendering techniques.
- Image quality descriptors.
- AI image-generation terminology.
- Positive and negative contextual signals.

A weighted scoring mechanism determines whether the
extracted text resembles an AI-generated image prompt.

This approach provides:

- Explainable classification decisions.
- Predictable processing behavior.
- No external LLM inference costs.
- Extensibility through a configurable knowledge base.

## 🧹 Prompt Cleaning and Optimization

Raw OCR output frequently contains irrelevant information,
including social media captions, promotional text,
headers, duplicated fragments, and formatting inconsistencies.

PromptLens processes extracted text through a dedicated
cleaning and optimization layer to produce a more
usable prompt while preserving its original intent.

The modular architecture allows future integration
with local LLMs or external AI providers.

## ⚡ Asynchronous Processing

OCR is a computationally intensive operation that can
take significant time depending on image complexity.

Instead of performing OCR within a synchronous HTTP request,
PromptLens delegates extraction to background Celery workers
using Redis as the message broker.

The frontend polls the extraction API to retrieve
the current processing status.

```text
QUEUED → PROCESSING → COMPLETED
                   ↘ FAILED
```

This architecture separates long-running processing
tasks from the request-response lifecycle.

## 🛠️ Tech Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Python, Django, Django REST Framework |
| OCR | PaddleOCR |
| Background Processing | Celery |
| Message Broker | Redis |
| Database | PostgreSQL |
| Media Storage | Cloudinary |
| Infrastructure | Docker Compose |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
AI-Prompt-Extractor/
├── frontend/       # React application
├── backend/        # Django REST API and processing pipeline
├── dataset/        # Prompt classification and evaluation data
├── docs/           # Project documentation
└── README.md
```

## 🚧 Engineering Challenges

### Long-running OCR requests

Moved computationally intensive OCR operations into
background Celery workers to avoid blocking HTTP requests.

### Prompt identification without paid AI APIs

Implemented a weighted rule-based classification engine
to identify AI image-generation prompts without relying
on external LLM services.

### Noisy OCR output

Developed a dedicated cleaning layer to remove irrelevant
text and formatting inconsistencies from extracted content.

### Persistent image storage

Integrated Cloudinary to separate image storage from
application servers and PostgreSQL persistence.

### Frontend and backend synchronization

Implemented API polling to synchronize the frontend
processing experience with asynchronous backend job states.

## 📈 Future Improvements

- Advanced document-layout and image-region detection.
- Improved classification accuracy through dataset evaluation.
- Optional local LLM integration using Ollama.
- Automated regression testing.
- Application monitoring and error tracking with Sentry.
- OCR performance optimization.
- Production deployment and infrastructure improvements.

## 📍 Project Status

The core MVP functionality has been implemented locally.

Current development focuses on testing, observability,
performance optimization, and production readiness.

## 👨‍💻 Author

**Rohit Gaikwad**

Software Developer | Full Stack Developer

[GitHub](https://github.com/rohit1396)
