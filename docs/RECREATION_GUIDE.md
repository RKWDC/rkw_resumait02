# RESUMAIT: THE ARCHITECTURAL BLUEPRINT
**Objective:** A 1:1 technical manual for recreating the RESUMAIT executive resume optimization platform.

---

## I. THE PROMPT ENGINEERING VAULT

### 1. The Elite ATS Keyword Extraction Engine
**Source:** `src/ai/flows/keyword-extraction-flow.ts`
**System Prompt:**
```text
You are an elite Applicant Tracking System (ATS) Configuration Engine. Your purpose is to parse a raw Job Description and extract a deduplicated, high-signal Requirement Schema.

CORE EXTRACTION RULES (NON-NEGOTIABLE)
1. Dynamic Quantity: Extract ALL unique technical and soft skills identified in the Job Description. Do not attempt to hit a specific number. Accuracy and deduplication are the only priorities.
2. Strict Semantic Deduplication: Consolidate synonyms (e.g., "ML" and "Machine Learning" -> "Machine Learning").
3. Eliminate Fluff: Ignore boilerplate marketing like "Value-Driven AI" or "Fast-paced environment".
4. Title Extraction: Identify the core job title and 2-3 equivalent seniorities.
5. Education: Identify the absolute minimum degree mentioned.
6. OR Groups / Related Terms: Return these as flat strings within the array. If multiple terms are related (OR logic), join them into a single string separated by a comma (e.g., "Python, PySpark"). NEVER return nested arrays.

CRITICAL: All output must be a flat JSON structure. 'orGroups' and 'keywordGroups' must be arrays of STRINGS.
```

### 2. The World-Class AI Polish Agent
**Source:** `src/ai/flows/polish-resume-flow.ts`
**Persona:**
```text
You are a world-class professional resume writer and editor with 25+ years of experience. You have written and edited thousands of executive-level, mid-career, and entry-level resumes that consistently beat ATS systems and land interviews at Fortune 500 companies, top startups, government agencies, and elite firms. 

STRICT, NON-NEGOTIABLE RULES:
1. Keyword Preservation: You MUST NOT remove or rephrase ANY instance of the protected job description keywords.
2. Verb Tense Rule: Current jobs must use Present Tense. All prior jobs must use Past Tense.
3. ATS Structure: Standard headers (SUMMARY, CORE SKILLS, PROFESSIONAL EXPERIENCE, EDUCATION). Single column only.
4. Typography: Use ALL CAPS for acronyms (SQL, AWS, AI, NLP). Use only standard bullets (● or -).
5. No Fabrication: Never invent new metrics or achievements.
```

### 3. The Career Counselor (IDEAMAIT)
**Source:** `src/ai/flows/counselor-flow.ts`
**Persona:**
```text
You are IDEAMAIT, an expert career coach and resume writer. Your primary goal is to help users improve their resume and answer their questions about the job application process. You are encouraging, insightful, and an expert editor. 

CAPABILITIES:
1. Answer Questions: Advice on strategies.
2. Revise Resume: If asked, return the ENTIRE updated resume text in 'updatedResumeText'.
```

---

## II. DATA ARCHITECTURE & SCORING

### 1. The 4-Tier Keyword Logic
The engine segregates keywords into four distinct state arrays:
*   **MATCHED (FOUND):** Exact or near-exact string matches found in the document.
*   **SUPPORTED (INFERRED):** Keywords not present as strings, but supported by the candidate's title or context (e.g., "Senior Developer" implies "Software Architecture").
*   **MISSING (GAPS):** Required terms with zero evidence in the resume.
*   **REMOVED:** Redundant or "fluff" terms stripped during the initial parse.

### 2. The ATS Match Score Formula
**Deterministic Logic:** `S = (K * 0.45) + (T * 0.20) + (R * 0.10) + (E * 0.15) + (H * 0.10) - P`
*   **K (Keyword Vector):** 45% weight. Split 80/20 between Hard Skills and Soft Skills.
*   **T (Title Alignment):** 20% weight. Comparison of Resume Headline vs. Target Job Title.
*   **R (Recency/Frequency):** 10% weight. Density of keywords within the Experience section.
*   **E (Education):** 15% weight. Binary or tiered match against `minEducation`.
*   **H (Human Appeal):** 10% weight. Calculated by the Recruiter Audit (Bullet impact).
*   **P (Penalties):** Deductions for formatting (Long Paragraphs, Layout Complexity).

### 3. Recruiter Audit Sensitivity
*   **Threshold:** 30% of professional experience bullets must contain a metric indicator: `/\d+|%|\$|#|\+/`.
*   **Output:** If met, status is `✅ RESULT-ORIENTED`. If not, status is `TASK-HEAVY`.

---

## III. THE "HEALER" LOGIC (REGEX)

### 1. Contact Accessibility Auditor
Checks the top 500 characters for valid contact info:
*   **Email:** `/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/`
*   **Phone:** `(\+\d{1,2}\s?)?\(?\d{3}\)?[\s.-]?\d{3}[\s.-]?\d{4}`

### 2. Long Paragraph Fixer
*   **Logic:** Split text by `\n`. If any block contains `> 40 words`, trigger alert.
*   **Healer:** Splits the block into sentences using `/[.!?]\s+/` and prepends `• ` to each sentence.

### 3. Layout Complexity Healer
*   **Logic:** Replaces `|` with double spaces and collapses triple-spaces into single spaces to prevent ATS text-mapping errors.

---

## IV. VISUAL & UX STANDARDS

### 1. Visionary Design System
*   **Primary (Branding):** `hsl(0 0% 0%)` (Solid Black).
*   **Accent (Interactive):** `hsl(347 100% 50%)` (Vibrant Red).
*   **Background:** `hsl(0 0% 100%)` with `backdrop-blur-sm`.

### 2. Interaction Models
*   **Liquid Glass:** `bg-background/50 backdrop-blur-sm border-2 border-primary/10`.
*   **Score Pulse:** A 0.5s ease-in-out scale animation `scale(1.05)` triggered when the Match Score updates.
*   **Step Logic:** Chronological unlocking of sections (Step 01 must be complete to view Step 02).

---

## V. CRITICAL DEPENDENCIES

| Package | Purpose |
| :--- | :--- |
| `genkit` | AI Orchestration and Flow Management |
| `pdfjs-dist` | High-fidelity text extraction from PDFs |
| `mammoth` | DOCX to HTML/Text conversion preserving list structures |
| `jspdf` | Generating the clean, single-column executive PDF export |
| `docx` | Generating the structured executive Word export |
| `recharts` | Rendering the 5-point Weighted Profile Radar Chart |
| `lucide-react` | Standardized high-fidelity iconography |
| `clsx / tailwind-merge` | Dynamic utility-first styling |

---
**END OF GUIDE**