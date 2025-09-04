Low-Latency Voice Agent Stack

This repository contains a production-ready, containerized voice agent stack designed for low-latency, real-time conversations. It integrates streaming STT, LLM, and TTS services, supports tool calls via a secure gateway, and includes a UI simulator for testing.

Overview

The system is composed of several microservices working in concert:

- Bridge (Python): The core voice agent. It joins a LiveKit room, manages the audio stream, and orchestrates the STT → LLM → TTS pipeline. It detects user intents and dispatches them as signed webhooks.
- Tool Gateway (FastAPI): A secure API gateway that receives tool requests from the Bridge. It handles authentication (HMAC), validation, rate limiting, and idempotency before queueing jobs for n8n.
- n8n (Workflow Automation): Consumes jobs from a Redis Stream to execute tool-related business logic (e.g., calling Shopify, sending an email).
- UI Simulator (Node.js/Express): A simple web interface to initiate calls and test the agent's voice capabilities in different languages.
- Infrastructure: A docker-compose setup with Redis for caching/queuing and Jaeger for distributed tracing.

Architecture Diagram

  +------------------+      +------------------+      +-----------------+      +-----------------+
  |                  |      |                  |      |                 |      |                 |
  |  LiveKit Cloud   |<---->|   Bridge (Py)    |----->| Gateway (Py)    |<---->|   n8n (JSON)    |
  | (SIP/WebRTC)     |      | (STT/LLM/TTS)    |      | (API/Queue)     |      | (Workflows)     |
  |                  |      |                  |      |                 |      |                 |
  +------------------+      +-------+----------+      +--------+--------+      +--------+--------+
         ^                          |                       ^                       |
         |                          | (traces)              | (traces)              | (poll)
         |                          v                       v                       v
  +------+-----------+      +-------+----------+      +----+---+----------+      +--+--------------+
  | UI Simulator     |<---->| Jaeger           |<---->| Redis (Streams)   |      | External APIs   |
  | (Node/JS)        |      | (OpenTelemetry)  |      | (Idempotency)     |      | (Shopify, etc.) |
  +------------------+      +------------------+      +-------------------+      +-----------------+

Quickstart

1. Prerequisites: Docker and Docker Compose must be installed.
2. Configuration: Copy the example environment file and fill in your API keys and secrets.
   cp .env.example .env
   Then edit .env with your credentials.
3. Build and Run: Use the Makefile to build and start all services in the background.
   make up
4. Test the UI: Open your browser to http://localhost:3101
   - Select a language.
   - Click "Start Call" to join a LiveKit room.
   - You should hear the agent speak. Use your microphone to talk back.
5. Test the Gateway: Use curl to send a test tool request (see Endpoint Reference below).
6. View Traces: Open Jaeger UI at http://localhost:16686
7. Stop Services:
   make down

Environment Variables

All configuration is managed via environment variables listed in .env.example. These include API keys for Deepgram, Groq, and ElevenLabs, LiveKit credentials, and security settings for the Gateway.

Endpoint Reference (Tool Gateway)

The Gateway exposes endpoints for tool calls and lifecycle events. All requests must include the following headers:
- X-Request-Id: A unique UUID for the request.
- X-Idempotency-Key: A unique UUID for ensuring the operation is only performed once.
- X-Timestamp: A UTC timestamp in ISO 8601 format.
- X-Signature: The HMAC-SHA256 signature.

Example: POST /tools/email

curl -X POST http://localhost:8080/tools/email \
  -H "Content-Type: application/json" \
  -H "X-Request-Id: $(uuidgen)" \
  -H "X-Idempotency-Key: $(uuidgen)" \
  -H "X-Timestamp: $(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -H "X-Signature: your_generated_signature" \
  -d '{
    "to": ["test@example.com"],
    "template_id": "welcome_email",
    "vars": {"name": "John Doe"}
  }'

Async Response (default):
{
  "ok": true,
  "accepted": true,
  "status_url": "/status/<request_id>"
}

Sync Response (?sync=true):
{
  "ok": true,
  "data": {"message_id": "n8n_mock_message_id_123"}
}

Error Response:
{
  "ok": false,
  "error": {"code": "VALIDATION", "message": "Validation error...", "details": []}
}

Latency Budgets

We aim for a fluid conversational experience by enforcing strict latency budgets, which are logged and monitored.
- STT First Partial: ≤ 120 ms
- LLM First Token: ≤ 120 ms
- TTS First Audio: ≤ 150 ms
- Barge-in Cancel: ≤ 30 ms

These are measured in the Bridge service and exported as OpenTelemetry metrics.

How to Import n8n Flows

1. Navigate to your n8n instance.
2. Go to the "Workflows" section.
3. Click "Import from File".
4. Select the desired JSON file from the /n8n/flows directory in this repository.
5. After importing, configure required credentials/env vars in n8n for Redis, HMAC secrets, and connectors (see n8n/README.md).

Troubleshooting

- Gateway 401 Unauthorized: Check that N8N_HMAC_SECRET is identical in the .env file for both the Gateway and the service calling it. Ensure the signature is correctly generated.
- Gateway 429 Rate Limit: Adjust RATE_LIMITS_* env vars. The Retry-After header indicates when to retry.
- Service Timeouts: If upstream providers (Deepgram, Groq, ElevenLabs) are slow, check their status pages and Bridge logs.
- Docker Networking: If services can't communicate, run docker-compose ps and check logs with docker-compose logs <service_name>.

Security Model

- HMAC Signature: All webhook requests to the Gateway are protected by an HMAC-SHA256 signature computed over timestamp, method, path, and request body hash.
- Replay Attack Prevention: X-Timestamp must be within a 60-second window. X-Request-Id is cached to prevent immediate replays.
- Idempotency: X-Idempotency-Key uses Redis SETNX with TTL to ensure a tool request is only processed once.

