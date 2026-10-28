# 🛠️ Troubleshooting

**[🇬🇧 English](Troubleshooting.md)** &nbsp;·&nbsp; **[🇪🇸 Español](Troubleshooting.es.md)**

## 1. Port Conflict (Port 8000 in Use)

If the default port 8000 is already occupied by another service on your Mac (Uvicorn, Django, Docker, Node.js, …):

- **Option A (Automatic):** In the server control panel, press the ✨ **"Suggest free"** button so Splash Monitor assigns the next available port (e.g. 8001 or 8005).
- **Option B (Custom):** Type the port you want in the text field. Splash Monitor uses its *Bridge Launcher* to run Splash on the chosen port without errors.
- **Option C (Free the port):** If you try to start on an occupied port, the app shows you which process holds it and offers a button to free it with one click.

## 2. Code Agents (`splash claude`, OpenCode, Codex, Hermes)

If you run `splash claude` in your terminal and see:

> `error: No ready Splash server. Run 'splash serve --model <HF_REPO_ID>' in another terminal first.`

Make sure that:

1. The Splash server is running with a model loaded (you'll see the green status in Splash Monitor).
2. If you started the server on a custom port (other than 8000), launch the agent directly from Splash Monitor's buttons so the app configures the connection environment variables (`ANTHROPIC_BASE_URL`, `SPLASH_PORT`) automatically.
