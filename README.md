# AI Quizmaster

Turn a topic into a practice quiz, answer the questions and request feedback on your results. React manages the quiz and timer. The [AI service](services/aiService.ts) selects Gemini or OpenRouter for generation and analysis.

## Try a session

With Node.js 22 and npm, run `npm ci` and `npm run dev` from this folder. Open the printed local URL.

1. Select Google AI or OpenRouter and enter a restricted test key for that provider. Reloading clears the key from React state.
2. Try **Python dictionaries** and select a question count. For OpenRouter, choose a model available to your account.
3. Submit the quiz and compare the feedback with a trusted reference. Generated answers can be wrong.

The browser sends requests directly to the provider. Use a local session you control and avoid private study material. A shared deployment needs a server-side integration for any operator-owned key. No key is required for `npm run build`.

## Checks

Run `npm run build` then `npm run preview`. Verify that the key dialog appears on refresh and that an invalid key produces an error. CI checks the bundle only.

[License](LICENSE)
