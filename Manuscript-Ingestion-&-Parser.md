## 1. Overview
The Manuscript Ingestion engine converts user-provided document formats into a secure, deterministic Markdown-based schema. To maintain the platform's strict Intellectual Property (IP) protection standards, all intake follows a "Convert-and-Purge" lifecycle. This process utilizes an **Immutable Pointer Architecture**: the author's original work (text and assets) is preserved without modification, while security is enforced through sandboxed verification and shadow mapping.

## 2. Intake Format Policy
To ensure structural integrity for line-level commenting and to mitigate binary-level security risks, Thing.pub enforces the following format limitations for upload:

| Format | Support Status | Rationale |
| :--- | :--- | :--- |
| **.docx** | ✅ **Supported** | Industry standard; structured XML allows for reliable, lossless extraction of text and assets. |
| **.epub** | ✅ **Supported** | Semantic HTML structure provides excellent preservation of chapter boundaries and media. |
| **.pdf** | ❌ **Not Supported** | Fixed-layout format hides semantic structure; high risk of embedded malicious objects. |

## 3. Backend: The Sanitization Pipeline
Handled entirely by the Rust security kernel (`Thing-Guard`) to ensure raw containers never reach long-term storage in the `api` schema.

### Step 1: Ingress & Validation
1. **Frontend Filtering**: The TypeScript frontend restricts picker selection to `.docx` and `.epub`.
2. **Buffer Transfer**: The file is streamed directly to the backend kernel.
3. **MIME Verification**: The kernel performs magic-byte inspection to verify file headers match the extension (NIST SI-7).
4. **Authenticity Seal**: The kernel generates a SHA-256 hash of the original file to anchor the version identity.

### Step 2: Pandoc Conversion & Shadow Mapping
The kernel utilizes **Pandoc** to transform the container into the platform's native Markdown while preserving 100% of the author's creative intent.
* **Asset Verification**: Embedded images are extracted to a sandboxed directory and scanned for malicious code. If an asset fails verification (e.g., embedded scripts), the entire ingestion is rejected to prevent storing a "modified" or unsafe work.
* **Shadow Mapping**: The kernel creates an immutable map between the author’s internal file references (e.g., `image1.png`) and the platform’s secure Object Storage location.
* **Vaulting**: Binary assets are moved to a hardened private bucket. The original filenames and relative positions within the text remain unchanged in the database content.
* **Layout Metadata**: Custom header styles and layout markers are identified and stored as `layout_metadata` to be re-applied by the frontend renderer, ensuring visual fidelity.

### Step 3: Indexing & Anchoring
Once mapped, the manuscript is indexed for the **Reference-Anchor Commenting Engine**:
1. **Chapter Splitting**: Content is split based on Header levels (`#` or `##`).
2. **Deterministic Indexing**: Every paragraph and image block is assigned a unique `p_index` and every word a `word_index`.
3. **Encryption**: Text content is encrypted using **AES-256-GCM** before being committed to `api.chapters`.

### Step 4: Secure Disposal (NIST SI-12)
The original `.docx` or `.epub` file and un-scrubbed temporary assets are purged from memory and temporary storage immediately after the database commit is verified.

## 4. Author Journey: Processing & Confirmation

To ensure authors retain absolute control over their work's presentation, a manual confirmation gate is enforced.

### State 1: Processing
* **UI Indicator**: Upon upload, the Author Dashboard displays a "Processing Manuscript..." status. This uses Supabase Realtime to update the progress indicator automatically.
* **Kernel Execution**: The Backend Sanitization Pipeline executes as defined in Section 3.
* **Notification Trigger**: Once the `api.chapters` commit is verified, a record is inserted into `api.notifications` for the author.

### State 2: Review & Validation
* **In-Platform Alert**: The author receives an in-app notification: "Manuscript Processed: Ready for Review."
* **High-Fidelity Preview**: The author is directed to a "Review Mode" viewer. This uses the actual platform renderer to show exactly how the manuscript looks (including images and special formatting) to readers.
* **Fidelity Check**: The author physically verifies that the rendering is identical to their intent.

### State 3: Acceptance & Reader Onboarding
* **Decision Gate**: The author clicks a **'Accept & Finalize'** button or **'Reject & Modify'**
    * Accept: This updates the manuscript status from `pending_confirmation` to `active`.
    * Reject: This updates clears the manuscript status from `pending_confirmation` and removed the record from the system.

* **Reader Recruitment**: Upon acceptance, the author is immediately presented with the **'Invite Readers'** onboarding screen.
    * **Option A**: Proceed to generate invitation codes or send direct emails.
    * **Option B**: 'I’ll do this later' (returns them to the main Author Dashboard).

## 5. Frontend: High-Performance Rendering
The frontend consumes the sanitized, encrypted Markdown to provide a lightweight reading experience.

### Virtual Scrolling & DOM Management
* **Viewport Isolation**: Only the chapters/paragraphs currently within the visible viewport are rendered in the DOM.
* **Asynchronous Loading**: Chapters are lazy-loaded from the `api.chapters` table as the user scrolls.
* **Clean-Room Rendering**: Content is rendered in a container with `user-select: none` and `contextmenu` disabled.
* **Shadow Asset Loading**: The viewer uses the `asset_map` to load the correct verified binary from the vault when it encounters an author's image reference.

## 5. Database Schema Mapping

```sql
-- api.chapters (Storage of immutable sanitized IP)
CREATE TABLE api.chapters (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    manuscript_id UUID REFERENCES api.manuscripts(id) ON DELETE CASCADE,
    chapter_number INT NOT NULL,
    title TEXT,
    content_encrypted TEXT, -- Original content encrypted with AES-256-GCM
    p_map JSONB,            -- Structural mapping for reflow
    asset_map JSONB,        -- Lookup: { "author_ref_name": "secure_storage_uuid" }
    integrity_hash TEXT,    -- SHA-256 seal of the source document
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable RLS for NIST AC-3 Compliance
ALTER TABLE api.chapters ENABLE ROW LEVEL SECURITY;
