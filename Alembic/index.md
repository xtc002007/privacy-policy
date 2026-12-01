# Privacy Policy for Alembic

**Last Updated:** December 1, 2026

At Alembic ("we," "our," or "us"), we respect that your notes, documents, and voice recordings are deeply personal. Alembic is engineered with a **Local-First architecture** so you remain in full control of your knowledge base.

This Privacy Policy explains how **Alembic: AI Note Taker & Scan** (`com.alembic.app`) handles your information when you use our mobile application.

---

## 1. Data Storage & Architecture

### A. Local-First Personal Knowledge (On-Device)
- **Notes, Tables, Photos, Audio & Chats**: Your saved notes, scanned photos, audio recordings, extracted Markdown tables, and knowledge taxonomy data are stored **locally on your device** in a local Realm database and local file storage.
- Alembic does **not** automatically upload or mirror your personal note library to cloud servers (no background cloud note sync).

### B. Account, Subscription & Quota Data (Stored on Cloud Backend)
If you choose to create an optional account or make an in-app purchase, we store only minimal operational records on our AWS backend (PostgreSQL over TLS):
- **Account Credentials (Optional)**: Username, optional email address, hashed password, and generated `user_id` when you register or sign in. Guest mode works without creating an account.
- **Purchase & Subscription Status**: Product tier, subscription status, and order verification metadata from Google Play Billing / Apple IAP.
- **Device Quota Identifier**: A pseudonymous app-scoped `deviceId` used solely to grant free starter AI credits and prevent abuse.

---

## 2. How AI Processing Works (Ephemeral Inference)

When you actively tap a feature that requires cloud AI intelligence—such as Visual Photo-to-Table OCR scanning, Deepgram Speech Transcription, or Grounded AI Chat—only the requested payload is sent over encrypted **HTTPS/TLS** to third-party inference providers:
- **Speech-to-Text**: Deepgram Nova-2 API processes uploaded audio clips in real time and returns transcripts directly to your device.
- **Vision & Text Distillation**: LLM inference APIs process scanned document images or text prompts and return structured Markdown tables and summaries directly to your device.
- **No AI Training & No Data Selling**: We **never sell** your data, do **not** run third-party ad SDKs, and do **not** allow your notes, photos, or recordings to be used to train public AI models.

---

## 3. Permissions We Request

- **Camera**: Capture multi-column documents, receipts, lab reports, and meeting whiteboards.
- **Microphone**: Record voice memos and live meetings for local playback and on-demand transcription.
- **Photo Library / Storage**: Import existing document images or export/copy your notes.

---

## 4. Your Rights, Control & Account Deletion

- **In-App Account & Data Deletion**: Signed-in users can permanently delete their cloud account, subscription/device links, and all local notes inside the app via **`Me` → `Data & Privacy` → `Delete Account & Data`**.
- **Web Deletion Portal**: You may also request deletion anytime via our [Account Deletion Portal](https://xtc002007.github.io/privacy-policy/Alembic/DeleteAccount.html).
- **Instant Local Wipe**: Guest and signed-in users can wipe 100% of local notes and media at any time via **`Me` → `Clear All Local Data`**.

---

## 5. Children's Privacy

Alembic is rated for general productivity and is not directed at children under 13. We do not knowingly collect personal information from children.

---

## 6. Contact Us

If you have any questions about privacy, data safety, or deletion requests, please contact support at:  
**[xtc002007@gmail.com](mailto:xtc002007@gmail.com)**
