# LedgerLens — AI-Powered Invoice Extractor Agent

Full-stack invoice extraction, OCR parsing, validation, and human-in-the-loop review application.

## Features

- **Document Upload**: Upload `PDF`, `JPG`, and `PNG` invoices.
- **OCR & PDF Extraction**:
  - **Spring Boot 3 Backend (`backend/`)**: Uses **Apache PDFBox 3** (`PDFTextStripper` + `PDFRenderer` fallback for scanned PDFs) and **Tesseract OCR (Tess4J)** for `JPG`/`PNG` and scanned documents.
  - **Live Cloud Preview (`server.ts`)**: Uses `pdf-parse`, `tesseract.js`, and optional multimodal AI structuring persisted in Cloud SQL PostgreSQL.
- **Automated Validation & Flagging**:
  - Extracts **Vendor Name**, **Invoice Number**, **Invoice Date**, **Total Amount**, **Tax Amount**, and **Currency**.
  - Automatically flags invoices with **missing/non-positive total amounts**, **future invoice dates**, or missing required metadata as `FLAGGED` for human review.
- **Human-in-the-Loop Review**: Edit extracted fields, inspect raw OCR text, add reviewer notes, and approve flagged invoices (`APPROVED`).
- **PostgreSQL Persistence**: Stores extracted invoice metadata, raw OCR text, validation flag reasons, reviewer notes, and approval timestamps.

## Running with Docker Compose (Spring Boot 3 + PostgreSQL + React)

```bash
docker compose up --build
```

Services started:
- **React Dashboard**: `http://localhost:3000`
- **Spring Boot 3 API**: `http://localhost:8080/api/invoices`
- **PostgreSQL 16**: `localhost:5432` (`invoices_db`)

## API Endpoints

- `POST /api/invoices/upload` — Upload multipart `file` (`.pdf`, `.jpg`, `.png`), extract fields, validate, and store in PostgreSQL.
- `GET /api/invoices` — List all invoices (optional `?status=FLAGGED|EXTRACTED|APPROVED`).
- `GET /api/invoices/{id}` — Fetch single invoice record.
- `PUT /api/invoices/{id}` — Edit extracted invoice fields and re-run validation.
- `POST /api/invoices/{id}/approve` — Validate and approve an invoice (`APPROVED`).
- `DELETE /api/invoices/{id}` — Remove an invoice record.
