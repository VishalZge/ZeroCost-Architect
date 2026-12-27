# ZeroCost-Architect
100% Free Autonomous Multi-Agent Coding &amp; QA Workflow on Google Colab T4 GPU (LangGraph + Ollama + Pydantic)


# 🚀 ZeroCost-Architect: Free Autonomous Coding & QA Agent

[![Open In Colab](https://google.com)](https://google.com<VishalZge>/<ZeroCost-Architect>/blob/main/ZeroCost_Architect.ipynb)
![License: MIT](https://shields.io)
![Python 3.10+](https://shields.io)

**Stop paying \$20–\$500/month for autonomous AI coding agents.**  
`ZeroCost-Architect` is a 100% free, open-source multi-agent software engineer built with **LangGraph**, **Pydantic**, and **Ollama** that runs completely inside a **free Google Colab T4 GPU (15GB VRAM)**—with **zero API keys**, **zero rate limits**, and **full privacy**.

---

## 💡 Why This Exists (The Problem It Solves)
Frontier coding agents (like Devin, Claude Code, and Cursor) require paid subscriptions or expensive API tokens. Students, indie hackers, and developers in emerging markets often hit paywalls before they can build real projects.

**ZeroCost-Architect solves this with three engineering tricks:**
1. **Dynamic VRAM Swapping (`keep_alive=0`):** Loads a 14B reasoning model (`DeepSeek-R1-14B`) to plan the architecture, unloads it instantly from GPU memory, and loads a fast 7B coding model (`Qwen2.5-Coder-7B`) to execute—fitting smoothly inside Colab's free 15GB T4 GPU.
2. **Automated QA & Self-Healing Loop:** Instead of outputting untested LLM code, a dedicated **QA Tester Agent** writes `assert` unit tests, runs them in a live Python subprocess sandbox, and forces the Worker to automatically debug and fix failures (up to 3 retries).
3. **1-Click Interactive Workflow:** Type any coding goal in plain English and automatically download the verified `app_final.py` module.

---

## 🏗️ System Architecture

```text
[User Goal] ──▶ [Architect (DeepSeek-R1 14B)] ──▶ Structured JSON Plan (Pydantic)
                                                          │
┌─────────────────────────────────────────────────────────┘
▼
[Worker (Qwen2.5-Coder 7B)] ──▶ [QA Tester] ──▶ [Subprocess Verifier]
        ▲                                                 │
        └────────── Self-Healing Loop (On Error) ─────────┘
                                                          │
                                                (All Tests Pass ✅)
                                                          ▼
                                              [Download app_final.py]
                                              
