## Hi, I'm Usama

I'm a backend developer working mainly in Go. I build REST APIs, data pipelines and AI-powered services, and I focus on making them secure and reliable: checking who is allowed to do what, validating input, and testing the fixes.

### Projects
* **[originVault](https://github.com/usamashoukatcs/originVault)**: Go pipeline that turns a topic into a finished video: AI script writing, text-to-speech, multi-source footage search and FFmpeg assembly, run from a local web dashboard.
* **[Jarvis](https://github.com/usamashoukatcs/Jarvis)**: personal assistant with an LLM tool-calling agent and an offline Naive Bayes intent classifier written from scratch.
* **[transcripto-ai](https://github.com/usamashoukatcs/transcripto-ai)**: Go API for speech-to-text, summaries and text-to-speech, with JWT auth and per-user access control.
* **[video-chat](https://github.com/usamashoukatcs/video-chat)**: real-time video calls, streaming and chat in Go with WebRTC (Pion) and WebSockets.

### Security fixes from auditing my own projects
* **Empty JWT signing key.** The key was read before `.env` loaded, so tokens were signed with an empty key and could be forged. Fixed in [transcripto-ai](https://github.com/usamashoukatcs/transcripto-ai/commit/52674a5) and [book-management](https://github.com/usamashoukatcs/book-management/commit/70e51ad).
* **IDOR (broken access control).** Users could read or delete other users' transcripts, books, carts and addresses. Each request is now checked against the user in the token: [transcripto-ai](https://github.com/usamashoukatcs/transcripto-ai/commit/52674a5), [book-management](https://github.com/usamashoukatcs/book-management/commit/70e51ad), [golang-ecommerce-store](https://github.com/usamashoukatcs/golang-ecommerce-store/commit/9e9a9ef).
* **Path traversal.** An audio path like `../../etc/passwd` made the server open any file on disk and send it for transcription. Paths must now stay inside the upload folder: [transcripto-ai](https://github.com/usamashoukatcs/transcripto-ai/commit/52674a5).
* **CSRF through GET routes.** Cart and order actions ran on GET requests. They now need POST or DELETE, and cookies are set to SameSite: [golang-ecommerce-store](https://github.com/usamashoukatcs/golang-ecommerce-store/commit/9e9a9ef).
* **FFmpeg filter injection.** Overlay text could add extra FFmpeg filters. Text is now validated and read from a file with expansion turned off: [originVault](https://github.com/usamashoukatcs/originVault/commit/01549d2).

### Tech stack
Go (Gin, Fiber, gorilla/mux, GORM) · MySQL, MongoDB, DynamoDB · AWS Lambda · WebRTC (Pion), WebSockets · Docker · Python · PHP (WooCommerce)

### Currently learning
Security engineering, software assurance, and building reliable data and AI systems.
