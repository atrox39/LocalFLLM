# LocalFLLM (Local First LLM)

LocalFLLM is a powerful, lightweight, and 100% client-side web interface designed to interact with local Large Language Models (LLMs) via your own Ollama server or any compatible API endpoint. 

The core philosophy of this project is **Local First**: all your chats, configurations, and contexts remain strictly on your machine. There are no middlemen, no external databases, and no installations required (no Docker, no Node.js, no backend setup). It is entirely contained within a single static HTML file.

## 🌟 Features

- **Zero Setup Required:** It's just a pure static `index.html` file. You can run it directly from your hard drive or host it on GitHub Pages, Netlify, or any static hosting service.
- **Persistent History (IndexedDB):** All your conversations are saved locally in your browser's IndexedDB. You won't lose your chats if you close or refresh the tab.
- **Import / Export JSON:** Easily back up your conversations or share specific chat contexts by exporting them to a `.json` file. You can import them back at any time.
- **Dynamic Configuration per Chat:** Each conversation maintains its own configuration state. You can have one chat talking to a coding model with low temperature, and another chat using a creative model with high temperature.
- **Secure Custom Auth Headers:** Need to connect to a secured local API or a proxy? You can set custom authorization headers (e.g., Bearer tokens). For security, this token is encrypted locally in your browser using AES encryption (CryptoJS) tied to your browser's fingerprint before being saved to IndexedDB.
- **Real-Time Streaming:** Watch the AI's response generate word by word instead of waiting for the full response.
- **Thinking Process Toggle:** For models that output internal reasoning (like DeepSeek or specialized Qwen models), the UI smoothly parses the `<think>` tags into a collapsible box, keeping the chat clean. You can also prompt the model to skip thinking entirely.
- **Markdown & Code Highlighting:** Full support for Markdown formatting, tables, and syntax highlighting for code blocks.

## 🚀 How to Use

1. **Get the file:** Download the `LocalFLLM.html` (or `index.html`) file.
2. **Open it:** Simply double-click the file to open it in your favorite modern web browser (Chrome, Firefox, Edge, Safari). Alternatively, access the hosted version if deployed on GitHub Pages.
3. **Configure your Server:** 
   - By default, it connects to a local Ollama instance running at `http://127.0.0.1:11434/api/chat`.
   - **Important:** If your Ollama server is running on a different port or IP, change the API URL in the "Chat Settings" panel.
4. **CORS Requirement:** Since this runs in a browser, your Ollama server must allow Cross-Origin Resource Sharing (CORS). 
   - To start Ollama with CORS enabled, use the following command in your terminal:
     ```bash
     OLLAMA_ORIGINS="*" ollama serve
     ```
5. **Start Chatting:** Select your model name (e.g., `llama3`, `qwen2.5`) and start typing!

## 🛠️ Built With

- **HTML5/JS/CSS:** Pure native web technologies.
- **Tailwind CSS:** For the modern, responsive dark-mode user interface (via CDN).
- **Marked.js & DOMPurify:** For safely rendering Markdown responses.
- **Highlight.js:** For beautiful code block formatting.
- **CryptoJS:** For local-first encryption of sensitive headers.
- **Lucide Icons:** For the sleek UI iconography.

## 🔒 Privacy Guarantee

This application makes **no external requests** other than fetching the CDN libraries for styling/parsing and the direct HTTP requests to your specified API URL (e.g., your local Ollama). No analytics, no tracking, and no cloud storage. Your data is yours.
