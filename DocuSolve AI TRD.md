# DocuSolve AI | Technical Requirements Document (TRD)

**Based on:** DocuSolve AI PRD (Original and Updated versions)
**Last updated:** 2026-12-18
**Version:** 1.0

---

## 1. Overview

This Technical Requirements Document (TRD) translates the Product Requirements Document's technical design refinements into concrete, implementable requirements. It bridges the gap between user-facing features and system implementation, specifying models, pipelines, SLAs, error handling, and validation criteria.

**Audience:** Engineers, QA, and DevOps teams implementing DocuSolve AI.

**Scope covers:** All technical design content from PRD Section 5 (Technical Design Refinements), including QA pipelines, quiz generation, grading, document processing limits, and error states.

---

## 2. QA Technical Design (FR-02): Question Answering

### 2.1 Model & Pipeline Specification

| Component | Specification |
|-----------|--------------|
| **Primary Model** | `huggingface/<model-id>` (e.g., `deepset/roberta-base-squad2` or similar open-source QA model) |
| **Embedding Model** | All-MiniLM-L6-v2 for semantic search within document |
| **Answer Extraction** | Span extraction from document text using model's start/end token probabilities |
| **Relevance Threshold** | Minimum 70% similarity between question embedding and document passage embedding |

### 2.2 Answer Quality Criteria

| Criterion | Threshold |
|-----------|-----------|
| **Answer Relevance** | ≥ 85% of answers must be directly supported by document text |
| **Source Span Quality** | Each answer includes 1-2 sentence excerpt with page number reference |
| **Unanswerable Detection** | When question not in document: system responds "Answer not found in the uploaded document" (not guessing) |
| **Hallucination Rate** | ≤ 15% of answers contain unverified information |

### 2.3 Latency SLA

| Metric | SLA |
|--------|-----|
| **Q&A Response Time** | < 10 seconds (including model inference + source retrieval) |
| **Timeout Handling** | Graceful error after 15 seconds with retry option |

---

## 3. Quiz Generation Technical Design (FR-03)

### 3.1 Question Generation Pipeline

| Step | Specification |
|------|--------------|
| **Keyphrase Extraction** | Extract top N key sentences/paragraphs using TF-IDF or TextRank (target: 3-5 key passages per 50-page document) |
| **Question Template Selection** | - MCQ: "According to the text, [question phrase]? A) [correct] B) [distractor] C) [distractor] D) [distractor]"<br>- Short-answer: Direct question requiring factual extraction from text |
| **Distractor Generation** | - Use embedding space to find semantically similar sentences to correct answer<br>- Select 3 distractors with cosine similarity 0.6-0.85 to correct answer<br>- Ensure exactly 1 correct answer per MCQ |
| **Question Validation** | - Automated check: exactly 1 correct answer per MCQ<br>- Document grounding: answer span must be verifiable in source text<br>- Diversity check: questions span ≥ 30% of document sections |

### 3.2 Question Count Configuration

| Parameter | Value |
|-----------|-------|
| **Default** | 5 questions |
| **User-configurable range** | 3-10 questions |
| **Minimum quality** | All generated questions must pass validation criteria |

### 3.3 Quiz Independence from Q&A

- Quiz generation resets all prior Q&A context
- Document context refreshed from uploaded file only
- No carry-over of previous answers or selections

---

## 4. Quiz Grading Technical Design (FR-04)

### 4.1 Grading Algorithm

| Operation | Specification |
|-----------|--------------|
| **Answer Comparison** | - MCQ: Match user selection against correct answer key<br>- Short-answer: Fuzzy matching (≥ 80% similarity) + exact match fallback |
| **Score Calculation** | (correct answers / total questions) × 100 |
| **Immediate Display** | Score calculated within 500ms of submission |

### 4.2 Explanation Generation

| Step | Specification |
|------|--------------|
| 1. Retrieve source passage containing correct answer | |
| 2. Extract key supporting sentence(s) | |
| 3. Format display: "Correct answer: [answer] (Source: Page X)" | |
| 4. Highlight missed questions in UI with explanation tooltip | |

### 4.3 Performance SLAs

| Operation | Maximum Time |
|-----------|-------------|
| Score calculation | < 500ms |
| Explanation retrieval | < 2 seconds |
| UI update after submit | < 1 second |
| Quiz generation (5 questions) | < 15 seconds |

### 4.4 Accuracy Target

| Metric | Target |
|--------|--------|
| Quiz item verifiability | ≥ 95% of quiz items must have verifiable source excerpts |
| Grading accuracy | 100% for MCQ, ≥ 90% for short-answer (with fuzzy matching) |

---

## 5. Document Processing Limits (FR-05 Technical Design)

| Limit | Specification |
|-------|--------------|
| **Maximum file size** | 20MB |
| **Maximum pages** | 100 pages |
| **Supported formats** | PDF (text-based), DOCX, TXT |
| **Processing timeout** | 30 seconds per 50-page document |
| **Memory limit** | 512MB per document processing task |

---

## 6. Error States & Fallback Behaviors (FR-05)

| Scenario | System Behavior |
|----------|----------------|
| **Model timeout** | Retry up to 3 times; then show "Service temporarily unavailable. Try again." |
| **Unsupported file format** | Show specific error: "Unsupported file type. Please upload PDF, DOCX, or TXT." |
| **Empty/document with no extractable text** | Show: "No text could be extracted from this file. Please upload a text-based document." |
| **Session reset** | Clear all: uploaded document, Q&A history, quiz state; start fresh |
| **Concurrent document upload** | Prompt: "Existing document will be replaced. Continue?" with Cancel/Replace options |

---

## 7. Technical Design Checklist (Pre-Implementation)

| # | Item | Status |
|---|------|--------|
| 1 | Hugging Face model selected and version pinned | |
| 2 | QA pipeline: embedding + span extraction configured | |
| 3 | Distractor generation: embedding-based similarity validated | |
| 4 | Quiz validation: exactly 1 correct answer per MCQ enforced | |
| 5 | Grading algorithm: fuzzy + exact matching implemented | |
| 6 | Explanation generation: source passage retrieval working | |
| 7 | Document limits: 20MB, 100 pages, format support confirmed | |
| 8 | Error states: all 5 scenarios have user-friendly messages | |
| 9 | Latency SLAs: measured and documented for each operation | |
| 10 | Session management: reset/privacy behavior tested | |
| 11 | Performance benchmark: baseline metrics established for pilot | |
| 12 | [Continue checklist as needed] | |

---

## 8. Success Metrics for Pilot

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| **Answer relevance** | ≥ 85% | Human review of 50 random Q&A pairs |
| **Source excerpt quality** | ≥ 95% include page refs | Automated check for page number presence |
| **Quiz MCQ correctness** | ≥ 90% valid | Automated validation of answer/distractor count |
| **Q&A latency** | ≤ 10s | Instrumentation in Q&A endpoint |
| **Quiz generation latency** | ≤ 15s (5 questions) | Instrumentation in quiz generation endpoint |
| **Grading accuracy** | ≥ 95% MCQ, ≥ 90% short-answer | Comparison with human grading on test set |
| **User trust** | ≥ 70% "answers felt trustworthy" | Tester survey after pilot session |

---

## 9. Operating Settings (Configured per Pilot)

| Setting | Value | Notes |
|---------|-------|-------|
| **Default question count** | 5 | Per PRD section 8 |
| **Question count range** | 3-10 | User-configurable |
| **Maximum file size** | 20MB | Operating setting, not frozen scope |
| **Maximum pages** | 100 pages | Operating setting, not frozen scope |
| **Minimum answer relevance** | 85% | Operating setting, not frozen scope |
| **Minimum source quality** | 95% include page refs | Operating setting, not frozen scope |
| **Maximum Q&A latency** | 10s | Operating setting, not frozen scope |
| **Maximum quiz generation latency** | 15s (5 questions) | Operating setting, not frozen scope |
| **HF model selection** | To be confirmed | Operating setting, not frozen scope |

---

## 10. Glossary

| Term | Definition |
|------|-----------|
| **FR** | Functional Requirement (from PRD) |
| **SLA** | Service Level Agreement |
| **MCQ** | Multiple Choice Question |
| **HF** | Hugging Face |
| **TF-IDF** | Term Frequency-Inverse Document Frequency |
| **TextRank** | Graph-based ranking algorithm for extractive summarization |
| **Cosine similarity** | Measure of similarity between two non-zero vectors, ranging from -1 to 1 |
| **Hallucination** | System generating information not present in source material |

---

## 11. Change Log

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-12-18 | Initial TRD derived from PRD technical design refinements (sections 5.1-5.5, 7, 8) |

---