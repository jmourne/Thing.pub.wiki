# AI, Piracy, and Crawlers: Technical Stance & Defense Strategy

Author intellectual property is non-negotiable. This page details the technical hurdles implemented to prevent LLM training, automated scraping, and unauthorized distribution, while ensuring all platform-generated insights remain free of Generative AI influence.

## 1. Zero-AI Architecture & Deterministic Analytics
The platform operates on a fundamental **Non-AI Infrastructure**. All metrics and insights provided to authors are the result of deterministic, human-triggered events.

* **Deterministic Metrics**: Insights such as "Read Completions" or "Hangtime" are calculated using standard mathematical aggregation performed by the **Rust backend**. No Generative AI or predictive modeling is used.
* **Technical Execution of Read Completions**: A `status_update` event is triggered when a reader's viewport intersects with the final element of a chapter, updating the `api.reader_progress` table.
* **Technical Execution of Hangtime (Dwell-Time)**: The **TypeScript** viewer tracks the browser `visibilityState`. A timer increments only while the tab is active and focused. This data is sent to the **Rust kernel** to calculate active reading time.
* **Human-Only Feedback**: Reader reviews are stored as raw text. There are no "AI Summaries"; authors receive the exact words of their readers.

## 2. Non-AI Sentiment & Comment Tracking
Comment analysis is achieved without LLMs using string processing and statistical grouping:
* **Word Frequency Grouping**: The Rust backend tokenizes reader comments and performs a frequency count on meaningful terms. Authors see a literal count of the words readers use most.
* **Lexicon Sentiment Mapping**: Comments are scanned against static, open-source dictionaries of weighted words. A sentiment score is generated based on predefined word values, not AI interpretation.
* **Sentiment Beats**: Simple frequency counts of predefined emotional responses triggered at specific manuscript coordinates.
* **Human-Only Feedback**: Reader reviews are stored as raw text. There are no "AI Summaries"; authors receive the exact words of their readers.

## 3. Anti-Crawler & LLM Defense
Standard `robots.txt` files are insufficient. A multi-layered defense keeps manuscripts out of training datasets:
* **Micro-Enclave Rendering**: Manuscripts are never served as static HTML. Content is fetched via the **Rust security kernel** and rendered dynamically into a hardened **TypeScript** viewer.
* **Obfuscated DOM**: The viewer utilizes techniques to prevent simple headless browsers (like *Selenium* or *Puppeteer*) from traversing the text tree to ingest content for LLM training.
* **Zero-Index Policy**: Manuscript content pages are explicitly excluded from search engine indexing and are protected behind authenticated sessions.
* **Compartmentalized Rendering**: Content is rendered strictly one chapter at a time. Content tokens are scoped to a specific `chapter_id`. In the event that a sophisticated actor circumvents active hardening, the exposure is limited to the single active chapter. Bulk capture requires separate, high-velocity requests which are immediately flagged by the ABAC logic.

## 4. Anti-Piracy Measures
To prevent manual piracy or bulk account sharing, the following logic is enforced:
* **Hardened UI**: Selection, right-clicking, screen-capture attempts, printing, downloading, and "Save As" functionality are disabled at the browser level.
* **Device Locking**: Hardware fingerprinting restricts access to two unique devices per user (presumably a mobile device & desktop/laptop)
* **Dynamic Watermarking**: Rendered pages contain non-removable identifiers tied to the unique Account ID. Leaks are identifiable via the forensic trail.

## 5. Real-Time Threat Mitigation
In alignment with the **Incident Response Plan**, the system monitors for scraping patterns:
* **Rate Limiting & ABAC**: The **Attribute-Based Access Control (ABAC)** logic tracks the velocity of chapter requests. 
* **The Kill-Switch**: If the system detects atypical behavior—such as high-speed chapter access—the **Manuscript-Specific Kill-Switch** is automatically toggled, revoking all content-access tokens instantly.

### Technical Implementation Note
All defensive logic is processed within the `trusted_backend` to ensure that even if the frontend is bypassed, the **SQLx** database connection remains protected by **Row-Level Security (RLS)** and the security kernel's validation logic.