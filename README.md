# Wisdom Circle

A mobile-first browser app for Pollinations community quest #23940. Ask a real-life question and receive three independent perspectives: optimist, skeptic and pragmatist.

## Run
Open the deployed site or serve this folder with `python -m http.server 8000`. Connect with Pollinations Pay, approve a scoped budget, and submit a question. Requests use the signed-in user's key and balance, never a developer secret. The default model is openai/gpt-5.4-nano. No server, database, or external inference backend is used.

## Safety and verification
Responses are general information, not professional advice. User input is rendered as text, not HTML. The connection widget stores the scoped key in session storage. Verify a live login and all three responses on the deployed HTTPS origin before submitting.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)
