[project]
name = "WALL-E"
tagline = "My day-to-day browsing agent, run by local AI models."
link = "https://tanayupreti.dev/projects/wall-e/"
status = "active"
year = "2026"
stack = ["JavaScript", "Chrome Extension", "MCP", "Python", "Ollama"]

[content]
A personal browsing agent run by local LLMs. A Chrome MV3 extension is driven
through a token-authenticated localhost bridge and an MCP server, so local
agents work in a real, signed-in browser session.

- Human-like input through `chrome.debugger`: cubic Bézier mouse paths with ease-in-out timing, Gaussian click targeting, overshoot correction and per-key typing
- Safety rules enforced in the extension itself: allowlisted sites only, it never submits, never ticks consent boxes and never presses Enter
- A retrieval memory of past form answers: 1,606 question/answer pairs extracted from 255 past sessions with a local Qwen3.5-9B and embedded with nomic-embed-text; on 200 held-out answers, retrieval raised accuracy from 70.5% to 75.5%
