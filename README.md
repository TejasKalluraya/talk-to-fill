# Talk to Fill

A portable, bilingual (Kannada / English) voice-assisted Form 6 demo. This repository is a clean-room rebuild based on the visible behaviour and feature description of the published Bluehost demo. It is not an export of Bluehost's private source code.

## Features

- Kannada and English UI.
- Eight-step sample Form 6 flow: name, relative's name, date of birth, gender, mobile, address, Aadhaar (optional), citizenship.
- Browser speech recognition where supported (`kn-IN` / `en-IN`).
- Optional Sarvam Kannada text-to-speech endpoint; the app still starts without an API key.
- Browser speech synthesis fallback for available voices.
- Editable answers, skip, undo, progress indicator and 90-second walkthrough timer.
- Demo-only privacy notice; no database and no form submission.
- Express server, health endpoint, rate-limited speech endpoint and Docker Compose.

## Run locally

Requirements: Docker Desktop, or Node.js 20+.

### Docker

```bash
docker compose up --build
```

Open <http://localhost:3000>.

### Without Docker

```bash
npm install
npm start
```

Open <http://localhost:3000>.

## Optional Sarvam TTS

The app does not require any key to start. If you want server-generated Kannada audio:

1. Copy `.env.example` to `.env`.
2. Add your Sarvam API key to `SARVAM_API_KEY`.
3. Restart the app.

Never commit `.env` or put a private API key in frontend JavaScript. If no key is set, the app uses browser speech synthesis when a suitable voice exists and shows a clear fallback when it does not.

## Voice input notes

Voice input uses the browser's Web Speech API. It requires microphone permission and a browser that implements `SpeechRecognition` / `webkitSpeechRecognition`. Browser and operating-system language support varies. The app remains usable through typed answers if speech recognition is unavailable.

## GitHub setup

1. Create a new public repository named `talk-to-fill`.
2. Extract this project folder.
3. In the folder, run:

```bash
git init
git add .
git commit -m "Build Talk to Fill demo"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/talk-to-fill.git
git push -u origin main
```

4. Replace `YOUR-USERNAME` with your GitHub username.
5. Confirm the repository is public and includes `docker-compose.yml` and `.env.example`.

## Hackathon checks

- Public repository: set visibility to Public on GitHub.
- Docker: `docker compose up --build` should start the app.
- Port: app listens on `0.0.0.0:3000`, mapped to host port 3000.
- No secrets required: app starts with an empty environment.
- `.env.example`: included with placeholders.
- Original code: source files are purpose-built for this demo; review and adapt them before submission to ensure they satisfy your event's authorship rules.

## Important scope / limitations

- This is a functional demo, not an official Election Commission service.
- Form data is held in browser memory only; refreshing the page clears it.
- Aadhaar is optional and is not transmitted or stored. For a real public deployment, avoid collecting Aadhaar unless legally necessary and add appropriate consent, minimisation, security and retention controls.
- Browser speech recognition may send audio to the browser vendor's recognition service, depending on browser implementation. Do not use real personal data in the demo.
- The app's speech endpoint is text-to-speech only. Speech recognition is handled by the browser.
- The visible reference URL did not expose its original source repository; exact pixel-perfect and feature parity must be checked against the live reference by the project owner.

## Project structure

```text
talk-to-fill/
├── public/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── server/
│   └── index.js
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── package.json
└── README.md
```
