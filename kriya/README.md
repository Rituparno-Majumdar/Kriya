# Kriya — Intent-Based Language (Logo Simplicity × Computational Thinking)

Kriya bridges intent-to-execution for non-technical users. 2-file Hermes core (agent.md + about-me.md) is the first intent surface.

## Structure
- agent.md — Hermes 24x7 assistant router (Unified OpenRouter: gemini-3.1-flash-lite:free -> deepseek-r1:free -> qwen -> deepseek-v4)
- about-me.md — SOUL of Rituparno Majumdar (TRCSC/BIS Indologist)

## Run
Hermes reads about-me.md first, routes via agent.md tools. See /root/andromeda for live 2-file source.

## Build
```bash
# Hermes gateway
systemctl status hermes-gateway
hermes status  # Model: gemini-3.1-flash-lite-preview Provider: google-ai
```
