---
name: universal-style-and-doc-validator
description: "Validate Markdown and HTML formatting, tables, and math syntax via local MCP."
---

<!-- THIN_OLLAMA_MCP_WRAPPER_V2 -->
# universal-style-and-doc-validator (Local MCP / Ollama Offload)
1. Validate Markdown and HTML files via `mcp-markdown-server` or local validator scripts instead of reading full documents into cloud context.
2. Offload large Markdown table or math rewrites to a local Ollama model (`$OLLAMA_HOST`).
3. Full style rubric: `references/full_playbook.md`.
