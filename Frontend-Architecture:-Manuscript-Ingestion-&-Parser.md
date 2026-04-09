## Overview
To maintain high performance and platform stability when handling large-scale literary works (100,000+ words), Thing.pub utilizes a distributed ingestion strategy. The platform employs a client-side TypeScript parser to split manuscripts into logical chapters before committing them to the secure Rust-backed kernel.

## 1. Data Architecture
The system follows a Parent-Child relational model within the hardened `api` schema to ensure atomic data loading and granular security.

### Schema Relationships
* **`api.manuscripts`**: Stores high-level metadata (Title, Author ID, Global Status, **Cover URL**).
* **`api.chapters`**: Stores the actual content, indexed by `manuscript_id`.
* **`api.invitations`**: Manages access control between readers and specific manuscripts.

## 2. Ingestion Workflow
The ingestion process is designed to minimize server load and provide authors with total control over the reading experience.

1. **File Upload**: Author uploads a single document (`.docx`, `.md`, `.txt`) and an optional **Cover Image**.
2. **Client-Side Parsing**: The TypeScript frontend parses the text for delimiter patterns (e.g., "Chapter X", "Part I", or custom headers).
3. **Draft Review**: The author is presented with a "Proposed Chapter Map," showing where the parser detected breaks.
4. **Manual Adjustment**: The author can manually merge, split, or rename chapters in the browser.
5. **Atomic Commit**: Once confirmed, each chapter is sent as an individual record to the database, and the cover image is uploaded to Supabase Storage.

## 3. The Parser Logic (TypeScript)
The frontend utilizes regular expressions to identify logical breaks without requiring the author to manually format their file.

### Default Regex Patterns
* `/(?:Chapter|CHAPTER|Section|SECTION)\s+(\d+|[IVXLC]+)/gm`
* `/^\s*#\s+.+/gm` (Markdown headers)

### Performance Optimization
By splitting the manuscript in the browser, the system avoids "Request Entity Too Large" errors and allows for real-time word count calculation and metadata extraction before the data is ever transmitted.

## 4. Security & Integrity
Every chapter committed to the `api.chapters` table undergoes the following security checks via the **Rust Security Kernel**:

* **RLS Validation**: Ensures the `auth.uid()` of the uploader matches the `author_id` of the parent manuscript.
* **Content Sanitization**: Removes malicious scripts or hidden tracking pixels from the raw text.
* **Forensic Preparation**: Prepares the text for session-based watermarking during the reading phase.

## 5. Scalability Considerations
* **Lazy Loading**: The reader UI fetches only the current and next chapter, preventing memory crashes on mobile devices when reading long-form content.
* **Indexing**: The `manuscript_id` and `chapter_number` columns are indexed to ensure `SELECT` queries remain sub-10ms even as the database grows to millions of rows.