# Streaming AI Responses with NGINX: Server-Sent Events (SSE) & Token Streaming

Understanding Token Streaming in an **Enterprise AI Data Assistant (Angular + Node.js + Ollama Phi-3 Mini + PostgreSQL + NGINX)** architecture.

<img src="./imgs/Enterprise AI Token Streaming Infographic.png" />
<img src="./imgs/Streaming AI Responses_ SSE and Token Streaming.png" />

---

## Executive Summary

The main idea is:
- **Without streaming:** Angular waits until Ollama generates the complete answer.
- **With streaming:** Angular starts displaying the answer while Ollama is still generating it.

> **Analogy:** Think of it like watching someone type a message instead of receiving the entire message after they finish typing.

---

# 1. First, understand the normal API request

Suppose a bank help desk executive asks:

> *"Show me the top 10 customers from Kolkata whose account balance is above ₹50,000."*

Without streaming, the request works like this:

## Without token streaming

1. **Angular**  
   Sends the user's question.
2. **NGINX**  
   Forwards the HTTP request.
3. **Node.js**  
   Processes the question and calls Ollama.
4. **Ollama (Phi-3 Mini)**  
   Generates the complete response.
5. **Angular**  
   Finally receives and displays the complete response.

### User experience

```text
[ 0 seconds ] ──────────────────────────────────────────────► [ 10 seconds ]
User clicks 'Ask'    (User sees a loading spinner for 10s)    Complete answer appears
```

For example, Angular receives:

```json
{
  "answer": "Here are the top 10 customers from Kolkata whose account balance is above ₹50,000..."
}
```

The browser doesn't display the answer until the full response is available.

---

# 2. Now understand token streaming

With streaming, the architecture remains almost the same.

The difference is that Ollama sends the generated response in smaller pieces rather than waiting for the complete response.

## With token streaming

- **Angular UI:** Displays generated text progressively
- **NGINX:** Passes streaming data without buffering
- **Node.js / Express:** Reads and forwards Ollama's stream
- **Ollama – Phi-3 Mini:** Generates response progressively

### What Angular displays while generation continues:

```text
AI Assistant: Generating...

Chunk 1: Here are the
Chunk 2: top 10 customers
Chunk 3: from Kolkata
Chunk 4: with account balances above ₹50,000...

Status: Complete
```

**Notice something important:**  
Angular doesn't need to wait for Ollama to finish generating the complete answer. It displays each incoming chunk as soon as it receives it.

---

# 3. What exactly is happening between Ollama and Angular?

Let's understand the responsibilities of each component:

| Component | Responsibility |
| :--- | :--- |
| **Ollama** | Generates tokens progressively |
| **Node.js** | Reads Ollama's response stream and forwards it |
| **NGINX** | Passes chunks without holding them in a buffer |
| **Angular** | Receives chunks and updates the UI |

For example, Ollama might produce:

```text
Token 1: Here
Token 2: are
Token 3: the
Token 4: customers
Token 5: from
Token 6: Kolkata
```

### Important Technical Details:
- **Tokens vs. Words:** Technically, tokens aren't necessarily complete words. They can be parts of words, punctuation, or other text fragments.
- **NDJSON Format:** Ollama commonly returns **Newline-Delimited JSON (NDJSON)** chunks, not necessarily standard SSE events:
  ```json
  {"model":"phi3","created_at":"2026-12-20T10:00:00.100Z","response":"Here","done":false}
  {"model":"phi3","created_at":"2026-12-20T10:00:00.150Z","response":" are","done":false}
  {"model":"phi3","created_at":"2026-12-20T10:00:00.200Z","response":" customers","done":false}
  {"model":"phi3","created_at":"2026-12-20T10:00:00.250Z","response":"","done":true}
  ```
- **Conversion:** Node.js can convert those NDJSON chunks into SSE (`text/event-stream`) for Angular.

---

# 4. Now let's understand your NGINX configuration

Your configuration:

```nginx
location /api/chat/stream {
    proxy_pass http://backend:3000;

    proxy_http_version 1.1;

    proxy_buffering off;

    proxy_cache off;

    proxy_read_timeout 300s;

    proxy_send_timeout 300s;
}
```

Let's understand each line using a real-life analogy.

### A. `location /api/chat/stream`

This tells NGINX:  
*"When a request comes to `/api/chat/stream`, apply these particular rules."*

For example:
```text
https://banking.example.com/api/chat/stream
```
Only this endpoint gets these streaming-specific settings.

---

### B. `proxy_pass http://backend:3000;`

This tells NGINX where your backend lives.

```text
NGINX
  │
  │ HTTP request
  ▼
Node.js Express
backend:3000
```

Here, `backend` is the Docker Compose service name. NGINX forwards the request to Node.js.

---

### C. `proxy_http_version 1.1;`

This configures the HTTP version NGINX uses to communicate with the backend.

HTTP/1.1 supports persistent connections and works well for streaming.

> **Note:** HTTP/1.1 is not mandatory for SSE itself. SSE can also work over HTTP/2.

---

### D. `proxy_buffering off;` (Most important setting)

First understand buffering. Imagine a delivery person collecting 10 parcels:
- **Buffering ON:** The delivery person collects all 10 parcels and delivers them together.
- **Buffering OFF:** The delivery person delivers each parcel as soon as it arrives.

In our AI application:

#### Buffering ON
```text
Ollama ──► Node.js ──► NGINX

Token 1 ──┐
Token 2 ──┤
Token 3 ──┼── NGINX stores chunks
Token 4 ──┘

After buffering:
NGINX ──► Angular (all chunks)
```

#### Buffering OFF
```text
Ollama ──► Node.js ──► NGINX ──► Angular

Token 1 ────────────────►
Token 2 ────────────────►
Token 3 ────────────────►
Token 4 ────────────────►
```

This allows Angular to display the response progressively.

> **Important:** `proxy_buffering off` doesn't generate streaming. Ollama and Node.js must already be streaming. It simply prevents NGINX from delaying the response.

---

### E. `proxy_cache off;`

Tells NGINX not to serve a cached response for this endpoint.

For AI chat responses, you generally want the current request's live response, not a previously cached response.

---

### F. `proxy_read_timeout 300s;`

This controls how long NGINX waits between successive reads from the backend.

Imagine:
```text
Ollama is generating a response.
Node.js sends a chunk.
Then Ollama takes some time to generate the next chunk.
```

If the backend remains silent longer than the configured timeout, NGINX may close the connection.

`300s` means **300 seconds (5 minutes) between successive reads**, not a guaranteed maximum total generation time.

---

### G. `proxy_send_timeout 300s;`

Controls the timeout between successive write operations while NGINX sends the request to Node.js.

It is not the timeout for Ollama generating its response.

---

### Disabling Buffering at Both Layers (NGINX & Node.js Header)

To guarantee that NGINX does not buffer responses across all environments:
1. **In NGINX:** Configure `proxy_buffering off;` inside the streaming location block.
2. **In Node.js:** Send `res.setHeader('X-Accel-Buffering', 'no');` from your backend endpoint.

**Why Both Matter:**
- `proxy_buffering off;` turns off NGINX's default behavior of accumulating upstream data into memory/disk buffers.
- `X-Accel-Buffering: no` acts as a **failsafe override** in case a higher-level NGINX block (like `http` or `server`) has buffering enforced.

---

# 5. What does Node.js actually need to do?

This is an important piece in your architecture. NGINX cannot independently read Ollama tokens and send them to Angular.

**Node.js must also implement streaming.**

### Basic Illustrative Example:

```javascript
app.get('/api/chat/stream', async (req, res) => {
    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache');
    res.setHeader('Connection', 'keep-alive');

    const response = await fetch('http://ollama:11434/api/generate', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({
            model: 'phi3',
            prompt: req.query.prompt,
            stream: true
        })
    });

    for await (const chunk of response.body) {
        const text = new TextDecoder().decode(chunk);
        res.write(`data: ${text}\n\n`);
    }

    res.write('data: [DONE]\n\n');
    res.end();
});
```

Here:
- `stream: true` tells Ollama to stream its output.
- `response.body` provides the incoming stream.
- `for await` reads incoming chunks.
- `res.write()` sends data progressively to the browser.

### Robust Production-Grade Implementation (NDJSON Parsing + Disconnect Abort):

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Enterprise AI Chat Stream Endpoint (POST recommended for prompt payloads)
app.post('/api/chat/stream', async (req, res) => {
    const { prompt } = req.body;
    
    if (!prompt) {
        return res.status(400).json({ error: 'Prompt is required' });
    }

    // 1. SSE & Buffer-Bypass Headers
    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache, no-transform');
    res.setHeader('Connection', 'keep-alive');
    res.setHeader('X-Accel-Buffering', 'no'); // Disables NGINX proxy buffering failsafe
    res.flushHeaders?.();

    // 2. Client Disconnect Management (AbortController)
    const abortController = new AbortController();
    req.on('close', () => {
        // Abort upstream Ollama request when user navigates away or cancels
        abortController.abort();
    });

    try {
        // 3. Connect to Ollama with streaming enabled
        const ollamaRes = await fetch('http://ollama:11434/api/generate', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                model: 'phi3',
                prompt: prompt,
                stream: true
            }),
            signal: abortController.signal
        });

        if (!ollamaRes.ok) {
            res.write(`data: ${JSON.stringify({ error: `Ollama error: ${ollamaRes.statusText}` })}\n\n`);
            return res.end();
        }

        // 4. Robust NDJSON Stream Buffer Parsing across network chunk boundaries
        const decoder = new TextDecoder('utf-8');
        let buffer = '';

        for await (const chunk of ollamaRes.body) {
            buffer += decoder.decode(chunk, { stream: true });
            const lines = buffer.split('\n');
            
            // Keep the last incomplete fragment in the buffer
            buffer = lines.pop() || '';

            for (const line of lines) {
                const trimmed = line.trim();
                if (!trimmed) continue;

                try {
                    const parsed = JSON.parse(trimmed);
                    if (parsed.response) {
                        // Forward clean text fragment in SSE framing
                        res.write(`data: ${JSON.stringify({ token: parsed.response })}\n\n`);
                    }
                    if (parsed.done) {
                        res.write(`data: [DONE]\n\n`);
                    }
                } catch (jsonErr) {
                    console.error('Failed to parse NDJSON line:', trimmed, jsonErr);
                }
            }
        }

        // Process any remaining buffered text
        if (buffer.trim()) {
            try {
                const parsed = JSON.parse(buffer.trim());
                if (parsed.response) {
                    res.write(`data: ${JSON.stringify({ token: parsed.response })}\n\n`);
                }
            } catch (_) {}
        }

        res.write(`data: [DONE]\n\n`);
        res.end();
    } catch (err) {
        if (err.name === 'AbortError') {
            console.log('Client closed connection; Ollama request aborted.');
        } else {
            console.error('Streaming error:', err);
            res.write(`data: ${JSON.stringify({ error: 'Internal streaming error' })}\n\n`);
            res.end();
        }
    }
});
```

---

# 6. What does Angular do?

Angular needs to read the incoming stream and update the UI.

One important difference: Angular's normal `HttpClient` usage generally exposes the completed response body, not a simple incremental text stream.

- For SSE, you can use the browser's `EventSource` API (supports GET by default).
- For POST-based chat prompts (recommended for banking), you can use `fetch()` with a readable response stream.

### Basic Fetch Example:

```typescript
const response = await fetch('/api/chat/stream?prompt=Hello', {
  method: 'GET'
});

const reader = response.body!.getReader();
const decoder = new TextDecoder();

while (true) {
  const { value, done } = await reader.read();
  if (done) break;

  const chunk = decoder.decode(value, {
    stream: true
  });

  this.answer += chunk;
}
```

*Note: This is simplified. An actual SSE client should parse event boundaries (`\n\n`) and extract the `data:` fields rather than append raw SSE framing to the UI.*

### Production Angular Service (POST with SSE Event Framing):

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class AiStreamingService {

  async streamChat(
    prompt: string, 
    onToken: (token: string) => void,
    onError: (error: string) => void,
    signal?: AbortSignal
  ): Promise<void> {
    try {
      const response = await fetch('/api/chat/stream', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ prompt }),
        signal
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      if (!response.body) {
        throw new Error('ReadableStream not supported.');
      }

      const reader = response.body.getReader();
      const decoder = new TextDecoder('utf-8');
      let buffer = '';

      while (true) {
        const { value, done } = await reader.read();
        if (done) break;

        buffer += decoder.decode(value, { stream: true });
        const events = buffer.split('\n\n');
        
        // Keep the last incomplete event frame in the buffer
        buffer = events.pop() || '';

        for (const event of events) {
          const lines = event.split('\n');
          for (const line of lines) {
            if (line.startsWith('data: ')) {
              const dataStr = line.replace('data: ', '').trim();
              if (dataStr === '[DONE]') {
                return;
              }
              try {
                const parsed = JSON.parse(dataStr);
                if (parsed.token) {
                  onToken(parsed.token); // Progressively update UI
                } else if (parsed.error) {
                  onError(parsed.error);
                }
              } catch {
                // Non-JSON SSE string fallback
                onToken(dataStr);
              }
            }
          }
        }
      }
    } catch (err: any) {
      if (err.name !== 'AbortError') {
        onError(err.message || 'Stream connection failed');
      }
    }
  }
}
```

---

# 7. Complete real-life architecture

## Enterprise AI Data Assistant (Local Docker Implementation)

- **Angular 22:** Displays AI response progressively (HTTP streaming response)
- **NGINX:** Reverse proxy · Buffering OFF · Long timeouts
- **Node.js / Express:** Authentication · Business logic · Stream forwarding
- **Ollama / Phi-3 Mini:** Local LLM · Token generation
- **PostgreSQL:** Separate database connection. Stores customer information, accounts, transactions, and audit records. Node.js accesses it when required by the application.

### Topology Diagram

```text
                 ┌──────────────┐
                 │  Angular 22  │
                 │     (UI)     │
                 └──────┬───────┘
                        │ HTTP / SSE Stream
                        ▼
                 ┌──────────────┐
                 │    NGINX     │
                 │ (Buffering OFF)
                 └──────┬───────┘
                        │ Unbuffered Stream
                        ▼
                 ┌──────────────┐
                 │   Node.js    │
                 │   Express    │
                 └──────┬───────┘
                        │
               ┌────────┴────────┐
               │                 │
               ▼                 ▼
        ┌─────────────┐   ┌─────────────┐
        │   Ollama    │   │ PostgreSQL  │
        │  Phi-3 Mini │   │  Database   │
        └─────────────┘   └─────────────┘
```

> **Topology Note:** PostgreSQL is directly connected to Node.js as a database dependency, not placed downstream of Ollama.

### Remember these four things:

1. **Ollama** generates tokens progressively.
2. **Node.js** reads and forwards those tokens.
3. **NGINX** must not hold the response in its buffer (`proxy_buffering off;`).
4. **Angular** reads the stream and progressively updates the UI.

**The most important distinction:**  
Streaming is an **end-to-end feature**. Enabling `proxy_buffering off` alone does not make your application stream.

This is exactly the architecture you can implement in your local Docker-based Enterprise AI Data Assistant before deploying it behind AWS ALB in production.

---

# 8. Enterprise Production Checklist

| Control / Capability | Why It Matters | Implementation |
| :--- | :--- | :--- |
| **`X-Accel-Buffering: no`** | Backend instructs NGINX to disable response buffering even if global buffering is on. | Node.js response header |
| **`response.ok` Validation** | Handles Ollama HTTP / model startup errors gracefully without crashing the stream. | Node.js stream handler |
| **Client Disconnect Handling** | Halts unnecessary LLM token generation when the user closes or refreshes the page. | `req.on('close')` + `AbortController` |
| **Stream Boundary Parsing** | Prevents JSON parsing syntax errors when network chunks split across NDJSON/SSE lines. | Chunk buffer + newline delimiter |
| **POST Request Body** | Protects sensitive banking prompts from query parameter leakage in URL logs/proxies. | `POST /api/chat/stream` |
| **Authentication & RBAC** | Ensures only authorized banking analysts/roles can execute AI queries. | Node.js JWT & middleware |
| **Heartbeat / Keepalive** | Keeps idle long-lived SSE connections from being dropped by intermediate firewalls/gateways. | Periodic SSE comments (`:\n\n`) |

<img src="./imgs/Enterprise AI Streaming Best Practices Infographic.png" />

### **Recommended request flow**

```
Angular
   |
   | POST /api/chat/stream
   | Authorization: Bearer <JWT>
   | Body: { "prompt": "..." }
   ▼
NGINX
   |
   | X-Accel-Buffering: no
   | proxy_buffering off
   ▼
Node.js / Express
   |
   ├── JWT Authentication & RBAC
   ├── Validate Ollama HTTP response
   ├── Parse NDJSON stream boundaries
   ├── Convert NDJSON → SSE
   ├── Handle client disconnects
   └── Send heartbeat events
   |
   ▼
Ollama (Phi-3 Mini)
   |
   | Progressive token generation
   ▼
Node.js → NGINX → Angular
   |
   ▼
Progressive AI response in UI
```

**Important implementation note:** For disconnect handling, listen to the response's `close` event and check `res.writableEnded` before aborting generation; don't blindly treat every incoming request's `close` event as a client disconnect.

This table is suitable for a Medium tutorial under the heading **"Production-Ready Considerations for AI Token Streaming."**

---

# 9. Technical Accuracy Assessment & Review

| Architecture Area | Technical Assessment | Required Implementation Standard |
| :--- | :--- | :--- |
| **Token Streaming Concept** | Correct | Progressive token delivery instead of full completion waiting. |
| **Architecture Topology** | Corrected | PostgreSQL and Ollama are parallel dependencies of Node.js. |
| **Ollama Token Generation** | Corrected | NDJSON stream records (`{"response":"...", "done":false}`). |
| **NGINX Buffering Explanation** | Corrected | `proxy_buffering off;` passes upstream data synchronously without local accumulation. |
| **NGINX Configuration** | Correct | `proxy_buffering off;`, `proxy_cache off;`, `proxy_read_timeout 300s;`. |
| **Timeout Semantics** | Corrected | `proxy_read_timeout` governs upstream read idle intervals; `proxy_send_timeout` governs write intervals. |
| **Node.js Stream Processing** | Corrected | Multi-chunk buffer assembly, NDJSON parse, and `AbortController` cancellation. |
| **Angular Stream Handling** | Corrected | `POST` method with `ReadableStream` SSE event frame boundary parsing (`\n\n`). |
| **Enterprise Security & Controls** | Enhanced | RBAC, error handling, cancellation, and `X-Accel-Buffering: no`. |

---

# 10. Official Documentation & References

- [Ollama API Documentation (Generate & Stream)](https://github.com/ollama/ollama/blob/main/docs/api.md)
- [NGINX Module ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [MDN Web Docs: Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
- [MDN Web Docs: Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Streams_API)
