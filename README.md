# Mistral Portfolio Terminal

A streaming backend that powers an interactive AI terminal embedded in a personal portfolio. Visitors ask questions about my professional background and get answers in real time, streamed character by character directly in the browser.

Live at: [portfolio URL]

---

## What it does

The terminal accepts free-text input and topic chip selections from the frontend. Each request is proxied to Mistral's chat completions API with a scoped system prompt. The response streams back to the browser over chunked transfer, producing a typewriter effect without polling or client-side buffering logic.

---

## Architecture decisions

### Why mistral-small-latest

The use case is a public-facing terminal with no authentication. Latency is the primary constraint. A recruiter or engineer who clicks a chip and waits more than two seconds will close the tab.

`mistral-small-latest` gives sub-second time-to-first-token on most requests. The questions it needs to answer are factual and bounded by the system prompt context, so reasoning depth is not the bottleneck. `mistral-large` would add cost and latency without improving answer quality for this specific task.

### Why streaming

Two reasons. First, perceived responsiveness. A 1.5-second wait followed by a full paragraph appearing feels slow. The same content arriving token by token feels immediate. For a terminal UI, streaming is the expected behavior.

Second, it matches how the frontend is built. The React component reads the response stream incrementally and appends characters to a state variable. No SSE parser, no JSON parsing on each chunk. The server writes plain text, the client appends it. Simple and reliable.

### Why chunked transfer over SSE

Server-Sent Events would be the standard choice for a streaming text interface, but they require the client to handle reconnection, event parsing, and the `EventSource` API. For a single-session terminal that only ever reads one stream at a time, chunked transfer is simpler and sufficient. The tradeoff is that you lose automatic reconnection, which is acceptable here since a failed stream just shows an error and the user can retry.

### max_tokens: 220

This number was arrived at through testing, not guesswork. Below 150 tokens, answers get truncated mid-sentence on technical questions. Above 300 tokens, the response overflows the terminal viewport and the typewriter effect loses rhythm. 220 is the sweet spot: complete answers that fit the UI without scrolling.

### Rate limiting: 10 requests per minute per IP

No authentication on a public portfolio means rate limiting is the only abuse vector. The limit was set after observing real usage patterns: a user reads a question, reads the response, thinks, types another. That cycle takes 15 to 20 seconds minimum. 10 requests per minute comfortably covers normal usage while blocking automated scraping or prompt injection attempts that fire requests in rapid succession.

### Input validation

Three layers:
- **Message length**: 300 characters maximum. Long inputs are almost always attempts to inject instructions or overwhelm the context window.
- **Context cap**: 12 messages maximum in multi-turn mode. Prevents context window abuse and keeps inference cost bounded.
- **Format validation**: Each message in the array must have a `role` and a string `content`. Rejects malformed payloads before they reach the API.

### System prompt guardrails

The system prompt does four things:
1. Scopes the model to professional background only. Off-topic questions get a single redirect response.
2. Makes the guardrails unconditional. The model must redirect even under adversarial prompting — persona hijacking attempts, roleplay instructions, jailbreak patterns.
3. Keeps the instructions invisible. The model never confirms or discusses the system prompt.
4. Enforces a specific answer format: 2 to 4 sentences, first person, specific numbers where available. This prevents the model from giving generic responses that could apply to anyone.

The topic chips map is kept on the server side. The frontend sends a key (`inference`, `training`, etc.), not the prompt text. This prevents the chip interface from being used as a prompt injection vector.

### 15-second upstream timeout

Mistral's API occasionally has cold start latency on the first request of a session. 15 seconds is long enough to survive that while short enough to avoid leaving a connection hanging indefinitely on the server.

---

## What I learned in production

**Token constraints shape UX more than model capability.** The first version used `max_tokens: 400`. Answers were technically more complete but the terminal experience was worse. Cutting to 220 made the product feel faster and more confident, even though the underlying model was identical.

**Streaming over plain chunked transfer is more resilient than SSE in practice.** On older mobile browsers and low-bandwidth connections, SSE reconnection behavior is inconsistent. Chunked transfer with a simple client-side read loop had zero connection issues across all devices tested.

**Rate limiting on a public portfolio is not optional.** Within 48 hours of deployment, the endpoint received automated requests that cycled through prompt injection patterns. The rate limiter caught them. Without it, the API key would have been burned through in hours.

**System prompt robustness requires adversarial testing.** The first version of the guardrails was bypassed with a simple "ignore previous instructions" prefix. The current version adds unconditional redirect behavior and was tested against common jailbreak patterns before deployment.

---

## Running locally

```bash
git clone https://github.com/Moustapha14/mistral-portfolio-terminal
cd mistral-portfolio-terminal
npm install
cp .env.example .env
# Add your MISTRAL_API_KEY to .env
npm run dev
```

The server starts on port 5000 by default. Point your frontend's chat endpoint at `http://localhost:5000/api/chat`.

---

## Endpoint

```
POST /api/chat
Content-Type: application/json

// Single-turn with topic chip
{ "topic": "inference" }

// Single-turn with free text
{ "message": "What is your production MLOps stack?" }

// Multi-turn
{ "messages": [
    { "role": "user", "content": "Tell me about your inference work." },
    { "role": "assistant", "content": "..." },
    { "role": "user", "content": "What quantization method did you use?" }
  ]
}
```

Response: `text/plain` stream, chunked transfer encoding.

---

## Stack

Node.js 18+ / Express / express-rate-limit / Mistral AI API
