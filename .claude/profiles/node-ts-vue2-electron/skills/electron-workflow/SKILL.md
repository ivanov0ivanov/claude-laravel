---
name: electron-workflow
description: Implement and validate Electron-safe feature changes across renderer, preload, and main process.
---

# Electron Workflow

1. Define process boundary.
2. Implement IPC contract with typed payloads.
3. Validate security defaults (contextIsolation, no remote).
4. Verify renderer UX and app packaging impact.
