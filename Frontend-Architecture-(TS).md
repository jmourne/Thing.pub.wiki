This document details the TypeScript frontend architecture for Thing.pub, focusing on the Secure Viewer model. The frontend is designed to handle user interaction and narrative delivery while strictly enforcing IP protection measures before the manuscript reaches the browser's Document Object Model (DOM).

## 1. System Topology
The frontend utilizes a **Hardened Client** model. While the Rust kernel manages cryptographic integrity, the TypeScript frontend is responsible for real-time security enforcement, hardware fingerprinting, and dynamic obfuscation of the manuscript content.

## 2. Integration Strategy
We utilize a security-first integration strategy to ensure the browser environment remains a "read-only" silo:
1.  **Identity & Hardware Lock (IA-2):** Upon initialization, the frontend generates a hardware fingerprint. Access is denied if the session exceeds the two-device limit or if the JWT fails signature validation via the Supabase client.
2.  **State Management:** Application state is handled via a secure, non-persistent store. Manuscript data is decrypted in-memory and never written to local storage or cookies.

## 3. Secure Viewer Architecture
The core of the frontend is the **Secure Viewer**, which implements the following technical controls:

| Component | Technical Implementation | Purpose |
| :--- | :--- | :--- |
| **Event Blocker** | Global listeners for `contextmenu`, `copy`, `cut`, and `print`. | Prevents standard OS-level text extraction. |
| **Key Inhibitor** | Intercepts keyboard shortcuts (Cmd+S, Cmd+P, Ctrl+U, etc.). | Blocks "Save Page" and "View Source" attempts. |
| **Dynamic Watermark** | Injecting non-removable reader-specific IDs into the UI layer. | Ensures any unblockable screen-capture leaks are traceable to a specific account. |
| **DOM Scrubbing** | Real-time monitoring of the DOM to prevent unauthorized extensions or scrapers from attaching to the text nodes. | Prevents automated scraping via headless browsers or malicious plugins. |

## 4. Component Hierarchy
* **Guardians (Higher Order Components):** Wrappers that verify authentication and hardware status before rendering protected routes.
* **The Parser:** A proprietary engine that converts manuscript beats into a rendered format that prevents standard text selection.
* **Feedback Kernel:** Real-time sentiment prompt triggers that capture reader emotion at specific narrative beats.
---
## 5. Implementation Strategy
The frontend must treat the browser as a hostile environment. Every manuscript beat requested must be validated against the current session's JWT. All CSS and JS are bundled and minified to prevent easy reverse-engineering of the security logic.