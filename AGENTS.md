# Gemini API Guidelines

- Before writing Gemini API code, check the `geminiDocs` MCP server (`gemini_search_docs` / `gemini_get_doc`).
- For direct documentation lookups, use https://aistudio.google.com/llms.txt as a documentation reference index, or append `.md` to any doc page URL (for example, https://aistudio.google.com/docs/models.md).
- Always use the current Google GenAI SDK (`google-genai` for Python, `@google/genai` for TypeScript/JavaScript). Never use legacy SDKs (`google-generativeai` or `@google/generative-ai`).
- Use the Interactions API (`client.interactions.create`) for new applications unless a specific feature requires `generateContent`.
- Use current recommended models (https://aistudio.google.com/docs/models.md) and avoid deprecated models.

## Project context (Expense Tracker)

- Kotlin / Android (Jetpack Compose) app; SMS debit parsing with Gemini models.
- The API key is entered by the user inside the app (not read from `GEMINI_API_KEY` or `.env`). Store it encrypted via Android Keystore (`androidx.security:security-crypto`), never in plaintext preferences, logs, or source control.
- Call the Gemini Interactions API directly over HTTPS (`POST https://generativelanguage.googleapis.com/v1beta/interactions`, `x-goog-api-key` header, `Api-Revision: 2026-05-20`) using OkHttp. There is no official Android/Kotlin Google GenAI SDK; the Java SDK pulls server-side dependencies (`google-auth`, `conscrypt`) and Firebase AI Logic does not support user-supplied API keys.
- Request structured JSON output (`response_format` with `type: "text"`, `mime_type: "application/json"`, `schema`) for extracting transaction details from SMS messages.
- Treat SMS bodies as sensitive financial data: get explicit user consent before sending them to the API and send only the minimum text necessary.
