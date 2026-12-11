# Rental Agreement Parser

An OCR-based document information extraction system for extracting structured information from Indian rental agreements.

## Features

- Scanned PDF and image processing
- Image preprocessing using OpenCV
- OCR using Tesseract
- Rule-based and context-aware information extraction
- Extracts landlord and tenant details
- Extracts property address and PIN code
- Extracts rent, deposit, advance and maintenance
- Extracts agreement dates and duration
- Extracts notice and other agreement terms
- Pydantic validation
- Confidence scoring
- FastAPI REST API
- Streamlit web interface
- Field-level evaluation using test documents

## Architecture

```text
PDF / Image
    ↓
OpenCV Preprocessing
    ↓
Tesseract OCR
    ↓
Text Cleaning
    ↓
Rule-Based Extraction
    ↓
Pydantic Validation
    ↓
Confidence Scoring
    ↓
Structured JSON
    ↓
FastAPI + Streamlit
```

## Technology Stack

```
| Technology | Application |
|---|---|
| Python | Core development |
| OpenCV | Image preprocessing |
| Tesseract OCR | Optical character recognition |
| Pytesseract | Python interface for Tesseract |
| Regular Expressions | Pattern-based information extraction |
| Rule-Based NLP | Contextual entity identification |
| Pydantic | Data validation and modeling |
| FastAPI | Backend API development |
| Streamlit | Frontend development |
| PyMuPDF / pdf2image | PDF processing, depending on implementation |
| NumPy | Image processing operations |

---

```
## Project Goals

This project explores the application of computer vision and rule-based NLP to automate information extraction from semi-structured legal documents.

The main objectives are:

1. Improve scanned document readability through image preprocessing.
2. Extract document text using OCR.
3. Identify important contractual entities using contextual extraction rules.
4. Validate extracted information using structured data models.
5. Improve explainability through evidence tracking and confidence scoring.
6. Develop an accessible document-processing application using FastAPI and Streamlit.

