# Ujjwal // Groq LLM Playground

A clean, Codex-inspired LLM engineering playground and inference workspace powered by the **Groq API**, featuring a custom 3D CPU processor logo and a Matrix binary-rain thinking background animation.

- **Live Website**: [https://llmplayground-jet.vercel.app/](https://llmplayground-jet.vercel.app/)
- **GitHub Repository**: [https://github.com/ujjwalgupta2160/LLM_playground](https://github.com/ujjwalgupta2160/LLM_playground)

---

## Features

- **Codex Workspace Layout**:
  - **Left Sidebar**: Custom 3D CPU processor logo (`U` / `UJJWAL`), `+ New task` reset button, quick-launch preset tasks (`Systems & Architecture`, `Mathematical & Logic`, `Practical & Business`, `Creative Exploration`), and live API connection indicator.
  - **Top Bar**: Workspace breadcrumb, live Groq model selector, `Code` export modal (cURL & Python), `Inspector` drawer toggle, and `Parameters` dropdown.
  - **Matrix Binary Rain**: Falling green `0`/`1` digital rain animation activates automatically behind the workspace whenever the LLM is thinking or streaming.
  - **Parameters & Key Menu**: Temperature slider, Max Tokens slider, Stop Sequences, Web Search toggle, Reasoning toggle, and Groq API Key management (`sessionStorage`).
  - **Inspector Drawer**: Real-time latency & throughput (`TTFT`, `Total Latency`, `Tok/Sec`), token usage breakdown (`input`, `reasoning`, `output`, `total`, rate-limit remaining), and rule-based prompt technique detection.

- **Direct Groq Streaming**:
  - Streams Server-Sent Events (SSE) directly from `https://api.groq.com/openai/v1/chat/completions` with English output enforced by default.
  - Model family capability gating (`openai/gpt-oss`, `qwen/qwen3`, etc.) for reasoning and built-in web search.
  - One-click **cURL** and **Python (OpenAI SDK)** code generation.

---

## Running Locally

Open `index.html` directly in your browser, or run a local static server:

```bash
python3 -m http.server 3000
```

Then visit `http://localhost:3000` and paste your Groq API key in **Parameters → Groq API Key**.

---

## Deploying to Vercel

### Option 1: Vercel CLI
```bash
npx vercel --prod
```

### Option 2: Import from GitHub
1. Go to [Vercel New Project](https://vercel.com/new) and import `ujjwalgupta2160/LLM_playground`.
2. Keep default settings (Framework Preset: **Other**, Root Directory: `.`) and click **Deploy**.
