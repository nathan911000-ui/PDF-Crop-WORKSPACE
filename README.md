# PDF-Crop-WORKSPACE (v27.00)

A browser-based, privacy-first **PDF-Crop-WORKSPACE** designed for scanned documents, receipts, invoices, forms, books, and multi-page photo batches. Built as a client-side web application powered by in-browser WebAssembly/JavaScript libraries (`pdf.js`, `pdf-lib`, `Tesseract.js`, `heic2any`, and `UTIF.js`), it combines high-precision page orientation and skew analysis, interactive workspace fine-tuning, lossless vector and PNG border cropping, 4-point perspective transformation, uniform output sizing, 8-language localization, and seamless Telegram Bot delivery via **[@NathanPDFBot](https://t.me/nathanpdfBot)**.

- **Repository**: [https://github.com/nathan911000-ui/PDF-Crop-WORKSPACE](https://github.com/nathan911000-ui/PDF-Crop-WORKSPACE)
- **Live Web App**: [https://pdf-crop-workspace.pages.dev](https://pdf-crop-workspace.pages.dev)
- **Telegram Bot Relay**: [@NathanPDFBot](https://t.me/nathanpdfBot)

---

## Key Features

### 1. Strict Two-Stage Image Processing Pipeline
To prevent skewed pages from distorting border detection, the workspace enforces a strict sequential processing pipeline:
1. **File Upload**: Single PDF document or multi-image batch upload (preserving exact user selection order).
2. **Automated Angle Analysis & Correction**: High-precision projection scoring detects fine page skew (`±10°` in `0.5°` increments) alongside browser-local OCR (`Tesseract.js`, `0°` vs. `180°` disambiguation), cardinal orientation candidates (`0°`, `±90°`, `180°`), blank-page detection, and heuristic confidence scoring.
3. **Interactive Angle Review & Fine-Tuning**: Users inspect page thumbnails and high-resolution previews before border detection begins.
4. **Standard & Irregular Border Detection**: Runs only after angles are confirmed, preventing tilted geometry errors.
5. **Per-Page or Batch Manual Border Fine-Tuning**: Supports both rectangular 4-edge cropping and irregular 4-point homography perspective correction.
6. **Lossless PDF Generation & Multi-Channel Delivery**: Exports locally (unlimited), via the native OS share sheet (unlimited), or via Telegram Bot (with per-account quota protection).

### 2. Automated & Manual Angle Correction
- **Instant Toggle (`Auto Correct Angle`)**: Switching auto-correction on or off updates previews and badges instantaneously from cached analysis results without re-analyzing the entire document.
- **Confidence & Status Badges**:
  - **Green (`High confidence (heuristic)` / `Confirmed`)**: High-confidence angle detection (`≥80%`) or user-confirmed/adjusted page.
  - **Yellow (`Medium confidence (heuristic)`)**: Medium-confidence detection (`65%–79%`).
  - **Red (`Low confidence (review)` / `Suggest ±X.X°`)**: Low-confidence detection (`<65%`) or suggested manual adjustment when auto-correction is disabled.
  - **Blue (`Blank Page`)**: Automatically identified blank page.
- **Precision Manual Controls**:
  - Continuous slider and nudge controls from **`-180°` to `+180°`** with selectable **`2°`**, **`1°`**, and **`0.5°`** step increments.
  - Quick **`-90°` / `+90°` rotation**, **`Reset to 0°`**, and one-click **Candidate Angle** suggestions.
  - Smart **Needs Confirmation** filter that automatically jumps to the next unconfirmed page upon confirmation while keeping pinned items visible in the review list.

### 3. Standard Rectangular & Irregular 4-Point Perspective Cropping
- **Full-Page & Single-Page Detection**:
  - **Start Auto Border Detection**: Processes the entire document, prompting whether to overwrite existing manual edits, adjust remaining unmodified pages only, or cancel.
  - **Detect Current Page Border**: Runs detection immediately on the active page without interrupting other pages.
- **Standard Rectangular Mode**: Drag top, bottom, left, and right crop edges directly on the canvas or adjust via percentage margin sliders (`0%`–`40%`) and the **Compact Crop (`11% / 8%`)** preset.
- **Irregular 4-Point Quad Mode**: Independently drag four corner handles on trapezoidal or skewed document photos to perform true **homography / perspective transformation** into a clean rectangular page.
- **Apply to All Pages**: Optionally synchronize the active page's rectangular margins or 4-point coordinates across all pages in one click.
- **Safety Locks**: Toggling **Irregular Crop** is locked during active detection; unchecking it after detection clears prior border progress back to **Pending Border**.

### 4. Multi-Format Batch Upload, Vector Preservation & Uniform Output Sizing
- **Supported Input Formats**:
  - **PDF**: Single multi-page `.pdf` document.
  - **Batch Images**: Multiple `.jpg`, `.jpeg`, `.png`, `.webp`, `.heic`, `.heif`, `.tif`, and `.tiff` (including multi-page TIFF) files arranged in exact selection order (PDF and image batches are strictly separated to maintain consistent output geometry).
- **Vector PDF Preservation & Lossless Raster Fallback**:
  - Standard rectangular PDF cropping uses `pdf-lib` (`embedPages` / `setCropBox`) to preserve vector content and selectable text where the source PDF structure and applied transformations are compatible. Some operations or source-PDF features may require a different rendering path; universal 100% preservation of every PDF feature is not guaranteed.
  - Image uploads and 4-point perspective warps are embedded as **lossless PNGs** to avoid secondary JPEG compression artifacts.
- **Uniform Output Size & Fit Modes**:
  - **Default Behavior**: Enabled by default for **PDF** uploads; disabled by default for **image batches** to preserve native cropped dimensions.
  - **Target Size Reference**: **Maximum Page Dimensions** across the document or **Custom Dimensions (`width × height` in `pt`)**.
  - **Fit Mode**: Choose between **Stretch to Fill** (fills target dimensions) or **Fit / Contain** (preserves original aspect ratio centered on the page).

### 5. Clean Workspace Architecture & Adaptive Themes
- **Distraction-Free Main View**: Keeps the landing interface focused on file upload, pipeline progress, single-page preview, zoom, and output delivery, while housing thumbnail rails, angle sliders, and border handles inside the dedicated **Full-Screen Workspace**.
- **Pinch-to-Zoom & Safe Navigation**: High-resolution canvas zoom controls (`+`, `-`, `Reset Zoom`) without zooming the surrounding UI chrome, plus leave-page warnings during active Telegram uploads.
- **Adaptive Day/Night Theme**: Automatically switches between **Light Mode** and **Dark Mode** based on local time, with manual override.

### 6. Multi-Channel Export, Telegram Bot Relay & Quota Rules (`@NathanPDFBot`)
1. **Save Locally (Unlimited)**: Download the processed PDF directly to your device with custom filename support. Local downloads run 100% in your browser with **no frequency, quota, or file-size limits**.
2. **Send to Telegram Bot ([@NathanPDFBot](https://t.me/nathanpdfBot))**:
   - **10-Character Verification Code**: Click **Generate Verification Code** (5-minute generation cooldown; **valid for 10 minutes** after generation; expires and clears automatically on refresh after 10 minutes if unpaired).
   - **24-Hour Active Pairing**: Once you send the code to `@NathanPDFBot` on Telegram, the paired session remains active for **24 hours**, with bot confirmations and PDF captions localized to your active UI language.
   - **Per-Account Delivery Quota & Live UI**: Enforced atomically via Cloudflare Durable Objects (SQLite) per bound Telegram account (`chatId`):
     - **Up to 2 sends per minute** and **up to 10 sends per hour** per Telegram account.
     - Live quota counters (**Available** / **Almost used up** / **Used up**) and exact **Next available time** are displayed directly in the export panel.
     - Quota is only counted after all PDF format and binding checks pass and right before `sendDocument` is invoked; failed or uncertain upstream deliveries remain counted to prevent abuse.
     - Built-in **`requestId` and SHA-256 `pdfHash` deduplication** prevents accidental duplicate deliveries while still allowing a clean retry with a new request if a previous Telegram attempt explicitly failed.
   - **File Size Limit**: Up to **50 MB (`50,000,000` bytes)** per PDF for Telegram Bot delivery.
3. **Share via System Sheet (Unlimited)**: Native Web Share API integration for mobile and tablet workflows (iOS / iPadOS / Android) with **no quota or frequency limits**.

---

## Supported Languages (8 Locales)

On every page load or refresh, the interface automatically detects the user's current region and language via **5-provider IP geolocation majority voting** (`ipapi.co`, `ipwho.is`, `api.country.is`, `1.1.1.1/cdn-cgi/trace`, and `ipinfo.io`, with timezone and browser locale tie-breaking/fallback). Users can also switch manually across **8 localized interfaces** at any time during a session without losing uploaded files or editing progress:

| Dropdown Order | Locale Code | Language / Region | Native Name |
| :---: | :--- | :--- | :--- |
| 1 | `en` | English (International) | English (International) |
| 2 | `en-US` | English (United States) | English (United States) |
| 3 | `en-GB` | English (United Kingdom) | English (United Kingdom) |
| 4 | `zh-TW` | Traditional Chinese (Taiwan) | 正體中文 |
| 5 | `zh-HK` | Traditional Chinese (Hong Kong / Macau) | 香港繁體 |
| 6 | `zh-CN` | Simplified Chinese (Mainland China) | 简体中文 |
| 7 | `zh-SG` | Simplified Chinese (Singapore / Malaysia) | 简体中文 |
| 8 | `ja` | Japanese | 日本語 |

---

## Step-by-Step User Guide

### Step 1: Upload Your PDF or Image Batch
1. Open the workspace at **[https://pdf-crop-workspace.pages.dev](https://pdf-crop-workspace.pages.dev)**.
2. Drag and drop a single **PDF** file or select multiple **images** (`JPG`, `PNG`, `WebP`, `HEIC`, `TIFF`) using the **Select Files** button.
3. Wait a few seconds for automated page orientation and skew analysis to complete.

### Step 2: Review & Confirm Page Angles in the Workspace
1. Click the green **Enter Workspace** button at the bottom of the left panel.
2. Browse pages using the thumbnail rail (with filters for **All**, **Suggested**, **Needs Confirmation**, and **Blank Pages**).
3. Toggle **Auto Correct Angle** on or off, or use the **`-180°` to `+180°` slider**, **`2° / 1° / 0.5°` nudge buttons**, **`±90°` rotation**, or **Candidate Angles** to fine-tune individual pages.
4. Click **Confirm Current Page Angle** or **Confirm All Angles & Proceed to Borders** to unlock the border detection stage.

### Step 3: Detect & Fine-Tune Page Borders
1. Choose between **Standard Rectangular Mode** (default) or enable **Irregular Crop** for 4-point perspective correction.
2. Click **Start Auto Border Detection** to process every page, or **Detect Current Page Border** for single-page detection.
3. Drag the crop edges or 4 corner handles directly on the preview canvas to refine boundaries. Optionally enable **Apply Current Page Border / Frame to All Pages** to synchronize settings across the entire document.
4. Click the green **Save** button in the bottom-right corner to save your adjustments and return to the main screen.

### Step 4: Configure Output Size & Export
1. *(Optional)* In the **Download / Delivery** panel, toggle **Uniform Output Size**, choose **Maximum Page Dimensions** or **Custom Dimensions (pt)**, and select **Stretch to Fill** or **Fit / Contain**.
2. Export your finished document using any of the three delivery methods:
   - **1. Save Locally**: Enter a filename and click **1. Save Locally** (unlimited).
   - **2. Send to Telegram Bot (`@NathanPDFBot`)**: Click **Generate Verification Code**, click the code box to copy it, send it to [@NathanPDFBot](https://t.me/nathanpdfBot) within **10 minutes**, and click **2. Send to Telegram Bot (@NathanPDFBot)** once paired (up to 2/min, 10/hour, max 50 MB).
   - **3. Share**: Click **Share via System Sheet** on supported mobile and tablet devices (unlimited).

---

## Technical Architecture

- **Frontend (`index.html`, v27.00)**: Pure client-side HTML5, CSS3, and Vanilla JavaScript deployed on **Cloudflare Pages**, with resilient CDN timeout and error recovery for `pdf.js`, `pdf-lib`, `Tesseract.js`, `heic2any`, and `UTIF.js`.
- **Telegram Relay & Quota Engine (`v27-deploy/cloudflare-worker-relay-v27.00.js`)**:
  - **Cloudflare Worker** endpoints: `POST /api/create-code`, `GET /api/check-code`, `GET /api/quota-status` (alias `/api/quota`), `POST /api/send-pdf`, and `POST /webhook`.
  - **Cloudflare KV (`BINDINGS_KV`)**: Stores 10-minute pending verification codes and 24-hour bound Telegram session records.
  - **Cloudflare Durable Objects (`QuotaLimiter` with SQLite)**: Provides transactional (`transactionSync`) atomic quota reservation (2/min, 10/hour per Telegram account), IP rate limiting (1/300s on `/api/create-code`; 15/60s on `/api/check-code`, `/api/quota-status`, and `/api/send-pdf`), `requestId` + SHA-256 `pdfHash` deduplication, 120-second `sending` → `uncertain` timeout transitions, and automatic 24-hour record cleanup.
- **Worker bindings and secrets**: Configure the KV namespace binding as `BINDINGS_KV`, the Durable Object binding as `QUOTA_LIMITER`, and the encrypted Worker secret as `TELEGRAM_BOT_TOKEN`. `ALLOWED_ORIGIN` may be set to the Pages origin; otherwise the Worker uses `https://pdf-crop-workspace.pages.dev`. The updated `/webhook` handler also requires the encrypted secret `TELEGRAM_WEBHOOK_SECRET` and validates the incoming `X-Telegram-Bot-Api-Secret-Token` header; requests without a matching secret are rejected with HTTP 401.
- **Telegram update-delivery mode**: The current code-pairing check calls Telegram `getUpdates` (long-polling/polling mode), while `/webhook` is a separate webhook receiver. Telegram does not allow `getUpdates` polling and an active webhook at the same time. Keep webhook mode unconfigured while using the current polling-based pairing flow, or change the update flow consistently before enabling a Telegram webhook. Merely adding `TELEGRAM_WEBHOOK_SECRET` does not switch the application from polling to webhook mode.
- **Privacy**: All PDF rendering, angle detection, OCR orientation checks, perspective transformation, and cropping run locally inside the user's browser. Files are only transmitted to the relay Worker if the user explicitly clicks **Send to Telegram Bot**.

---

## License & Commercial Use

Copyright (c) 2026 **Nathan**. All Rights Reserved.

- **Non-Commercial Use (Free)**: Free to use, copy, modify, and distribute for personal, educational, academic, or non-commercial purposes under the terms of the [LICENSE](./LICENSE) file.
- **Commercial Use (Prior Written Permission Required)**: Any commercial deployment, SaaS integration, paid document processing service, or internal for-profit business use requires prior written authorization and a separate commercial license from the Copyright Holder.

**Commercial Licensing Inquiries**: [NathanGithub123@gmail.com](mailto:nathangithub123@gmail.com)

---

## Feedback & Corrections

Corrections, bug reports, edge-case samples, translation suggestions across the 8 supported languages, and commercial licensing inquiries are warmly welcome (**歡迎指錯**). Please open a GitHub Issue in [PDF-Crop-WORKSPACE](https://github.com/nathan911000-ui/PDF-Crop-WORKSPACE/issues) or email [NathanGithub123@gmail.com](mailto:nathangithub123@gmail.com).

---

## Topics & Keywords

`pdf-crop-workspace` `pdf-cropper` `pdf-deskew` `angle-correction` `perspective-correction` `homography` `document-scanner` `border-detection` `batch-image-to-pdf` `client-side-pdf` `cloudflare-pages` `cloudflare-workers` `durable-objects` `telegram-bot` `multilingual-web-app` `ocr-preprocessing`
