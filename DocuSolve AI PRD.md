# DocuSolve AI | Product Requirements Document

# 1. Problem and objective

Students and self-learners spend significant time digging through long lecture notes, PDFs, and textbooks to find specific answers or create practice questions before exams. Existing general-purpose chatbots can give ungrounded or hallucinated answers that do not match course material. The goal of DocuSolve AI is to let users upload a study document and immediately run interactive question-answering and quiz generation powered by open-source Hugging Face models—keeping answers tied directly to the uploaded content.

**Primary users:** Students uploading study materials to ask questions and test themselves. **Operational users:** Pilot maintainer monitoring model latency, answer accuracy, and document-processing errors.

# 2. Frozen scope

**In scope:** A single web interface supporting upload of text-based documents (PDF, DOCX, or TXT); interactive question-answering grounded in the uploaded document using a Hugging Face QA/LLM model; automated generation of multiple-choice and short-answer quizzes from the uploaded text; answer verification with a brief source excerpt; and clear error/fallback states for unsupported or unreadable files.

**Out of scope:** User accounts, cloud document history, collaborative sharing, handwriting/OCR scanning for image-only PDFs, voice input/output, fine-tuning custom models, paid API billing integrations, mobile app installs, or LMS (Canvas/Moodle) plugins. No production deployment is authorized at this stage.

# 3. What users do

1. **Student (Q&A):** Uploads a study file, enters a question about the material, and receives an answer along with the matching source snippet from the document.
2. **Student (Quiz):** Selects a quiz type (multiple-choice or short-answer) and question count, completes the generated quiz, and reviews their score alongside explanations pulled from the source text.
3. **Pilot maintainer:** Tests a curated set of sample lecture notes and question sets to check answer relevance, quiz clarity, and processing time across Hugging Face models—without storing personal user files or details.

**Example:** Uploaded file: *OS_CPU_Scheduling.pdf* (12 pages) · Q&A: "What is the turnaround time formula?" → $TAT = \text{Completion Time} - \text{Arrival Time}$ (Page 4) · Quiz: 5 multiple-choice questions generated · Score: 4/5 with source explanations. These are illustrative values, not targets or promises.

# 4. Requirements and acceptance criteria

| ID | Requirement | Pass condition |
|---|---|---|
| FR-01 | Allow users to upload a single text-based document (PDF, DOCX, or TXT) on the main page with no sign-in required. | Supported files are parsed and confirmed ready for querying; unsupported formats or empty/image-only files show a clear error message instead of failing silently. |
| FR-02 | Answer user questions using only the uploaded document via a Hugging Face model, showing the answer and a brief source snippet. | Questions covered in the document return a relevant answer paired with a supporting excerpt. When the answer is not present in the text, the system states "Answer not found in the uploaded document" rather than guessing. |
| FR-03 | Generate an interactive quiz (multiple-choice or short-answer) based strictly on the uploaded document, allowing users to choose the number of questions. | Generated questions have one clear correct answer and plausible distractors (for MCQ). Quiz generation works independently of prior Q&A turns. |
| FR-04 | Grade completed quizzes and display the score along with the correct answer and source-based explanation for each item. | Submitting a quiz immediately calculates the exact score and highlights missed questions with explanations linked to the document text. |
| FR-05 | Enforce document size and processing timeouts gracefully so long documents or slow model inference do not freeze the interface. | A loading indicator displays while processing; if a model call times out or fails, the user sees a retryable error message without losing their uploaded file or typed question. |
| FR-06 | Handle session resets and document privacy cleanly. | Uploading a new document or clicking "Clear" wipes the previous document, Q&A history, and quiz state from the active view with no leftover context leaking into new answers. |

# 5. Pilot plan and readiness

1. **Review the PRD:** Walk through the unanswerable-question, corrupted-file, ambiguous-quiz, and model-timeout scenarios with the team. Resolve the operating decisions below and agree on acceptance criteria before building.
2. **Establish a baseline:** Collect a small set of representative student documents (notes, handouts, short chapters) and note how long students currently take to locate answers and write practice questions manually.
3. **Validate the pilot when authorized:** Run a benchmark comparing DocuSolve AI's answers and quiz questions against human-reviewed ground truth. Ask student testers whether the answers felt trustworthy and whether the quizzes helped exam prep.
4. **Make the decision:** The project owner reviews accuracy, model latency, and tester feedback. Proceed to broader rollout only if the agreed hallucination, usability, and response-time targets are met; otherwise switch to a stronger Hugging Face model or narrow the supported document types.

**Before sign-off:** Confirm the exact Hugging Face model(s) to use (for Q&A and quiz generation); set maximum file size and page limits; define minimum accuracy thresholds and maximum acceptable latency; and decide the default question count range for quizzes. These are operating settings, not additions to the frozen scope.