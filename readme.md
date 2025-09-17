# **OCR-SOL (AI Layer)** — Quality-Gated OCR Pipeline  
_Computer Vision preprocessing • Engine routing • Confidence-aware post-correction • Optional LLM assist_

[![CV](https://img.shields.io/badge/Computer%20Vision-OpenCV-5C3EE8)](#)
[![OCR](https://img.shields.io/badge/OCR-Tesseract%20%7C%20PaddleOCR-6c3bf5)](#)
[![LLM](https://img.shields.io/badge/AI-Optional%20LLM%20cleanup-8A2BE2)](#)
[![Privacy](https://img.shields.io/badge/Privacy-PII%20redaction%20%7C%20Ephemeral-10b981)](#)
[![License](https://img.shields.io/badge/License-MIT%20or%20Private-999999)](#)

> ✂️ **Goal**: Convert messy scans and photos into **clean, copy-ready text** using a CV-first pipeline, engine routing, and **confidence-aware** post-correction (LLM used only as a scalpel, not a sledgehammer).

---

## 🔥 What this AI layer provides (developer view)

- **Preprocess** inputs (deskew, denoise, binarize, contrast, orientation) for stable OCR.
- **Route** to the right OCR engine (Tesseract / Paddle / optional cloud) by **language & quality**.
- **Score** token/line confidence and **retry** with alternate params only when needed.
- **Post-correct** with locale dictionaries, regex packs, and **guarded LLM** edits for low-confidence spans.
- **Structure** paragraphs, bullets, and light tables → Markdown.
- **Observe** latency, confidence, CER/WER; **protect** privacy with ephemeral processing & PII redaction.

---

## 🧭 Architecture (AI services only)

flowchart LR
  U[Client or Upstream API] --> A[AI Ingress]
  A --> Q[Queue]
  Q --> W[Worker]
  W --> P[Preprocess OpenCV]
  W --> E[OCR Engine Router]
  E --> T[Tesseract]
  E --> PD[PaddleOCR]
  E --> CL[Cloud OCR Optional]
  W --> S[Scoring]
  W --> C[Postcorrect Rules]
  W --> L[LLM Cleanup Optional]
  W --> M[Markdown Builder]
  W --> R[Results Store]
