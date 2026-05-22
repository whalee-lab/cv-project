# cv-project

## CV project (1) — Document Understanding & Invoice Processing (End-to-end)
- Why: real-world business value (finance automation), strong CV/portfolio signal, easy to demo.
- Difficulty: ★★★★☆
- Doability: ★★★★☆ (fits ML + CV + backend + frontend + transformers/VLMs)
- Resume value: Very high (enterprise automation + deployed API + frontend dashboard)
- Core idea: ingest invoices/receipts (scanned images or PDFs), perform OCR, extract structured entities (vendor, date, items, totals), validate/flag anomalies, store records via backend, and present a neat frontend for review/approval.

- Tech stack
  1. CV: Tesseract/TrOCR/Donut or a Vision-Language model (e.g., LayoutLM/Donut)
  2. Backend: FastAPI or Flask serving inference + PostgreSQL (or Mongo for flexible schema)
  3. Frontend: React (Vite) dashboard for upload & review
  4. DevOps: Docker, Kubernetes manifests, GitHub Actions + simple canary deploy
  5. Tests: PyUnit for API + unit tests for parsing; e2e test with Playwright optional

- Core deliverables (turn into issues)
  1. Data ingestion + OCR pipeline (notebook + API)
  2. Entity extraction model (train/fine-tune, demo notebook)
  3. Backend inference endpoint + DB persistence
  4. Frontend upload/review UI + validations
  5. CI pipeline with tests + Dockerfile + k8s manifest
  6. Readme + demo video/GIF

- Acceptance criteria (issue checklist)
  1. OCR accuracy on test set >= baseline (show metrics)
  2. End-to-end demo that accepts an image → structured JSON
  3. Unit tests for parsing logic passing in CI
