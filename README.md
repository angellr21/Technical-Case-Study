# Technical-Case-Study
Technical implementation strategy for Client-Side AI image processing and secure Government API integration on constrained infrastructure.
#
# 🚀 Edge AI & USCIS API Integration: Technical Case Study
> **Role:** Lead Full Stack Developer  
> **Live Project:** [Aro Group Services](https://aroeservices.com)
## 📖 Overview
This project involved building a robust immigration management platform capable of processing biometric passport photos and tracking USCIS case statuses in real-time.
The core engineering challenge was **implementing modern AI capabilities (Background Removal) within a restricted Shared Hosting environment**, which prohibited traditional server-side Python/TensorFlow implementations due to resource limits.
## 🏗️ Technical Architecture
### 1. Client-Side AI Processing (Edge Computing)
Instead of processing images on the server, I shifted the workload to the client's browser using **WebAssembly (WASM)** and **ONNX Runtime**.
*   **Problem:** Server timeouts (PHP `max_execution_time`) and memory limits prevented server-side image segmentation.
*   **Solution:** Implemented `onnxruntime-web` to load the **RMBG v1.4** (and U2Net) models directly in the user's browser via the GPU/CPU.
*   **Result:** Zero server load for image processing, near-instant feedback for the user after initial load, and strict privacy (biometric data never leaves the client for processing).
### 2. Resilient "Chunked" Model Delivery
*   **Challenge:** The Hostinger network layer frequently terminated downloads larger than 10MB, making it impossible to serve the 170MB AI model file reliably.
*   **Algorithm:** Developed a custom JavaScript `ChunkedDownloader` class.
    *   Slices requests into 5MB byte-ranges (`Range: bytes=0-5242880`).
    *   Downloads chunks sequentially.
    *   Reassembles the `Blob` in client memory using `Int8Array`.
    *   Implements automatic retry logic for specific failed chunks.
### 3. USCIS Production API Integration
Integrated the official US Citizenship and Immigration Services (USCIS) Torch API.
*   Implemented secure **OAuth2 Client Credentials** flow.
*   Developed a Laravel Service wrapper (`UscisApi.php`) with robust error handling (401/503/429).
*   Managed the full lifecycle migration from **Sandbox** to **Production**, ensuring compliance with federal security standards (HTTPS, Header sanitization).
## 🛠️ Technologies Used
### Backend
*   **Laravel 10 (PHP 8.2):** Robust MVC architecture.
*   **Secure API Consumption:** Guzzle HTTP Client with OAuth2.
*   **Queue Management:** Database drivers for asynchronous tasks.
### Frontend & AI
*   **WebAssembly (WASM):** For near-native execution speed in browser.
*   **ONNX Runtime:** Multi-platform AI inference engine.
*   **JavaScript (ES6+):** Custom logic for tensor pre-processing and image masking.
*   **TailwindCSS:** Responsive, modern UI design.
### Infrastructure
*   **Hostinger Shared Hosting:** Optimized via `.htaccess` (COOP/COEP headers) to enable `SharedArrayBuffer` for multi-threaded WASM execution where supported.
## 📈 Key Outcomes
*   **99.9% Operations Uptime:** successfully migrated to USCIS Production environment.
*   **Cost Reduction:** Avoided the need for expensive GPU Virtual Machines (VPS) by utilizing client hardware.
*   **User Experience:** Delivered an app-like experience on the web with instant visual feedback.
---
*Developed by [Angel Ramirez](https://www.linkedin.com/in/angellr21/)*
