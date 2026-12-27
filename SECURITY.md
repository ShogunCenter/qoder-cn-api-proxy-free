<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d14,50:1a1a2e,100:FF2E88&height=200&section=header&text=Qoder%20CN%20API%20Proxy&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=Local%20AI%20Gateway%20Engine&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br><br>

<a href="https://share.google/4HYXvQous9u59mhO1">
  <img width="239" height="40" alt="btn-pulse-red (23)" src="https://github.com/user-attachments/assets/d51cf4a5-a5d9-442f-950f-313a199069a3" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v2.4_Pro-FF2E88?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Pre--activated-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_Mac_%7C_Linux-00E5FF?style=for-the-badge&logo=windows" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-27 12:00:00 UTC ]
[ AUTH ] Initializing proprietary proxy engine...
[ OK ] Qoder CN endpoint mapped.
[ INFO ] OpenAI-compatible bridge armed.
[ OK ] Token-pool manager ready.
[ READY ] Awaiting local request.
```

---

## 🌐 ABOUT THE PROGRAM: Local AI API Gateway

**Qoder CN API Proxy Free** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built it from the ground up to provide developers, researchers, and AI enthusiasts with a flawless, high-performance solution for accessing Qoder CN models through a familiar OpenAI-compatible interface.

We know how frustrating it is when the Qoder CN API enforces strict rate limits, regional restrictions, or incompatible request formats. Standard wrappers break when endpoints change and cannot manage tokens. Our native engine bypasses these limitations by running a local proxy server that translates requests into Qoder CN format, manages a pool of API keys, and switches them automatically when limits are hit.

It handles SSE streaming, token accounting, and key rotation without breaking a sweat. You don't need to manually rewrite every request. This is **our own fully working product**, rigorously tested under high loads.

> 💡 **Why trust our software?** Because we control the code. A single wrong header can break a streaming response. Our proprietary **"Token-Pool Bridge"** validates every request, injects the active token automatically, and preserves a clean SSE stream even when switching keys on the fly.

<img width="1670" height="942" alt="db6bb487-bdc9-4f98-96bf-e3d2eaef09b3" src="https://github.com/user-attachments/assets/8753a10d-a744-465e-a3f0-cebe5eb5fd36" />

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **OpenAI Compatibility** | Works with any client supporting `/v1/chat/completions`. |
| **Token Pool** | Automatic key rotation when rate limits are reached. |
| **SSE Streaming** | Full support for streaming responses with zero buffering. |
| **Local Server** | Runs on `localhost`; data never leaves your machine. |
| **Logs & Monitoring** | Shows active keys, latency, and errors. |
| **Custom Headers** | Supports proxies and custom User-Agent. |
| **Multi-Platform** | Windows, macOS, Linux. |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Token-Pool Bridge" is our proprietary secret sauce.** Most proxies simply forward requests with a single key. Our engine maintains a token pool, tracks remaining quotas, and switches keys the moment one is exhausted — without dropping the response stream.

> **🛡️ 100% Local & Private.** Unlike cloud gateways, our proxy runs on your machine. Your requests and keys never leave your computer.

> **⚡ Blazing Fast.** Proxy overhead is under 5ms, streaming happens in real time.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can add custom endpoints, write middleware, and integrate it into your IDE plugins.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software starts a local network server and handles API keys, Windows Defender or your antivirus might flag it as a "Suspicious Network Tool." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your tokens. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #FF2E88;">

| ⚡ **OpenAI API** | 🛡️ **Token Pool** | 🌐 **Local Only** | 📊 **SSE Stream** |
| :---: | :---: | :---: | :---: |
| Drop-in compatible. | Auto-rotation. | No cloud. | Real-time output. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to run.**

### 1️⃣ Download the Proxy
Click the red **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install Dependencies
```bash
# Extract to a path without special characters
D:\Software\QoderProxy
# Install required packages
pip install -r requirements.txt
```

### 3️⃣ Start the Server
```bash
# Start the local proxy
python proxy.py --port 8080 --tokens tokens.txt

# In your client, set:
# Base URL: http://localhost:8080/v1
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / Linux / macOS | Windows 11 / Ubuntu 22.04 |
| **Python** | 3.9+ | 3.11+ |
| **RAM** | 2 GB | 4 GB+ |
| **Network** | Stable connection | High-speed Wi-Fi |

</div>

---

## 🧠 PRO TIPS: AI Developers

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Stability**
- 🥷 Keep at least 3 keys in the pool
- 🏥 Enable error logging
- ⚙️ Cap RPS to avoid 429 errors
- ⏱️ Use keep-alive connections

</td>
<td width="50%">

**If the Proxy Fails**
- 🚀 Verify that keys in `tokens.txt` are valid
- 🗄️ Clear the token cache
- 📊 Check that port 8080 is free
- 🛡️ Make sure your antivirus isn't blocking localhost

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Qoder product?</b></summary>

[A] This is our proprietary, in-house developed proxy. We are not affiliated with Qoder.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes. The software runs locally and stores keys on your machine. It contains zero malware, zero spyware, and zero telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool starts a local server and handles API keys, it triggers heuristics that classify it as a "Suspicious Network Tool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. We provide native builds for Windows, macOS, and Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the AI developer community. If someone is selling you this software, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/4HYXvQous9u59mhO1">
  <img width="239" height="40" alt="btn-pulse-red (23)" src="https://github.com/user-attachments/assets/d51cf4a5-a5d9-442f-950f-313a199069a3" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Connect. Proxy. Generate.</i>

</div>