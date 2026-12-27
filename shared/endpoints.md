# Endpoint Presets — pointing the OpenAI SDK at any base URL

The OpenAI SDKs default to `https://api.openai.com/v1`. Override the base URL + API key and the same code drives a different backend. This file is the copy-paste reference for the well-known ones.

**Rules of thumb**
- The base URL almost always ends in **`/v1`** (the SDK appends `/chat/completions`, `/models`, …). A common failure is passing the server root (`http://localhost:11434`) instead of `http://localhost:11434/v1`.
- Local/self-hosted servers usually **ignore** the API key, but the SDKs still require a **non-empty** string. Pass a placeholder.
- The **model id is endpoint-defined.** Run `client.models.list()` (`GET /v1/models`) to see what a server offers, then pass the exact string. Don't hardcode OpenAI model names against a local server.
- Set it once, in an env var, so switching endpoints is a config change, not a code change: `OPENAI_BASE_URL` + `OPENAI_API_KEY` are read by the Python and TS SDKs automatically. (The legacy `OPENAI_API_BASE` is still honored by some third-party tools; prefer `OPENAI_BASE_URL`.)

---

## Hosted OpenAI-compatible endpoints

| Provider | `base_url` | API key env (typical) | Notes |
|---|---|---|---|
| **OpenAI** | `https://api.openai.com/v1` (default) | `OPENAI_API_KEY` | The reference implementation. Only endpoint with the full surface (Responses, Batch, Files, strict JSON Schema, etc.). |
| **Groq** | `https://api.groq.com/openai/v1` | `GROQ_API_KEY` | Fast inference. Note the `/openai/v1` path, not `/v1`. |
| **Together AI** | `https://api.together.xyz/v1` | `TOGETHER_API_KEY` | Model id = HF-style repo (e.g. `meta-llama/Llama-3.3-70B-Instruct-Turbo`). |
| **Fireworks** | `https://api.fireworks.ai/inference/v1` | `FIREWORKS_API_KEY` | Model id like `accounts/fireworks/models/...`. |
| **OpenRouter** | `https://openrouter.ai/api/v1` | `OPENROUTER_API_KEY` | Aggregator. Model id = `vendor/model`. Optional ranking headers — see below. |
| **DeepSeek** | `https://api.deepseek.com` (or `.../v1`) | `DEEPSEEK_API_KEY` | Models `deepseek-chat`, `deepseek-reasoner`; the reasoner returns `message.reasoning_content`. |
| **xAI (Grok)** | `https://api.x.ai/v1` | `XAI_API_KEY` | OpenAI-compatible chat + tools. |
| **Perplexity** | `https://api.perplexity.ai` | `PERPLEXITY_API_KEY` | `sonar*` models; web-grounded. No `/v1` suffix. |
| **DeepInfra** | `https://api.deepinfra.com/v1/openai` | `DEEPINFRA_API_KEY` | Note the `/v1/openai` path. |
| **Cerebras** | `https://api.cerebras.ai/v1` | `CEREBRAS_API_KEY` | |
| **Mistral** | `https://api.mistral.ai/v1` | `MISTRAL_API_KEY` | *Partly* compatible — chat/tools work; some params differ. Mistral also ships its own SDK. Verify per feature. |
| **z.ai / Zhipu GLM** | `https://api.z.ai/api/paas/v4` (intl) / `https://open.bigmodel.cn/api/paas/v4` (CN) | `ZAI_API_KEY` / `ZHIPUAI_API_KEY` | GLM models. **Verify the exact path in current z.ai docs** — the paas path has changed across versions; some tool schemas (chrome/computer-use MCP) are rejected. |
| **[Vooqi API](https://vooqi.xyz/)** | `https://vooqi.xyz/v1` | `VOOQI_API_KEY` | [Docs](https://vooqi.xyz/docs/guide.md). Group-scoped key; use an exact model ID visible to that key. Documentation only; not runtime-tested. |

> Base URLs and paths drift. When one fails, WebFetch the provider's "OpenAI compatibility" doc (see `live-sources.md`) and confirm the exact path and model ids.

### OpenRouter extra headers (optional but recommended)

```python
client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=os.environ["OPENROUTER_API_KEY"],
    default_headers={
        "HTTP-Referer": "https://your-app.example",  # for OpenRouter rankings
        "X-Title": "Your App Name",
    },
)
```

---

## Local / self-hosted servers

All keyless by default — pass any non-empty placeholder key. Ports below are defaults; users often change them.

| Server | `base_url` (default port) | Model id | Notes |
|---|---|---|---|
| **Ollama** | `http://localhost:11434/v1` | `llama3.1:8b`, `qwen2.5:7b`, … (`ollama list`) | Key: any (`"ollama"`). Some params (`logprobs`, strict schema) unsupported. |
| **llama.cpp** (`llama-server`) | `http://localhost:8080/v1` | the single loaded model (any string often works) | Great Chat Completions + streaming + basic tools; no `json_schema` strict on older builds. |
| **vLLM** (`vllm serve`) | `http://localhost:8000/v1` | the HF repo id you served | Broad compatibility incl. tool calling (`--enable-auto-tool-choice`) and guided/structured decoding. Set `--api-key` to require auth. |
| **LM Studio** | `http://localhost:1234/v1` | the loaded model id (see the app) | Key: any (`"lm-studio"`). |
| **Text Generation Inference (TGI)** | `http://localhost:8080/v1` | `tgi` (or the served id) | Messages API compatible. |
| **LocalAI** | `http://localhost:8080/v1` | configured model name | Drop-in; feature set depends on backend. |
| **SGLang** | `http://localhost:30000/v1` | the served model id | OpenAI-compatible router. |

```python
from openai import OpenAI

# llama.cpp / vLLM / LM Studio / Ollama — same code, different URL
client = OpenAI(base_url="http://localhost:8000/v1", api_key="not-needed")

models = [m.id for m in client.models.list().data]   # discover what's loaded
resp = client.chat.completions.create(
    model=models[0],
    messages=[{"role": "user", "content": "Hello"}],
)
print(resp.choices[0].message.content)
```

---

## Azure OpenAI (special case — not a plain `base_url`)

Azure OpenAI is OpenAI-compatible in spirit but differs in three ways: (1) you address a **deployment name**, not a model id; (2) you must pass an **`api-version`**; (3) use the dedicated **Azure client** rather than a `base_url` override.

```python
from openai import AzureOpenAI

client = AzureOpenAI(
    azure_endpoint="https://<your-resource>.openai.azure.com",
    api_key=os.environ["AZURE_OPENAI_API_KEY"],   # or Entra ID token via azure_ad_token_provider
    api_version="2024-10-21",                      # pin a supported version
)

resp = client.chat.completions.create(
    model="my-gpt4o-deployment",   # DEPLOYMENT name, not the model id
    messages=[{"role": "user", "content": "Hello"}],
)
```

- TypeScript: `import { AzureOpenAI } from "openai"` → `new AzureOpenAI({ endpoint, apiKey, apiVersion, deployment })`.
- C#: `Azure.AI.OpenAI` package → `new AzureOpenAIClient(new Uri(endpoint), new AzureKeyCredential(key)).GetChatClient("<deployment>")`.
- Entra ID (AAD) auth: use `azure_ad_token_provider` (Python) / `getBearerTokenProvider` (TS) instead of `api_key`.
- Azure also exposes a newer **`/openai/v1/` unified path** that the standard `OpenAI()` client can target with a `base_url` — treat as preview and verify in Azure docs.

---

## Choosing / requiring auth on your own server

- **vLLM:** `vllm serve <model> --api-key sk-mysecret` → clients must send it.
- **llama.cpp:** `llama-server --api-key sk-mysecret ...`.
- Behind a reverse proxy (nginx/Caddy/LiteLLM), auth is usually enforced there; the client just sends `Authorization: Bearer <key>`, which is exactly what the SDK does with `api_key`.
- **LiteLLM proxy** is a common way to put an OpenAI-compatible front door over *many* backends (including Anthropic, Bedrock, Vertex): point `base_url` at the LiteLLM server and use its virtual keys/model names.

---

## Sanity-check a new endpoint in one line

```bash
curl -s $BASE_URL/models -H "Authorization: Bearer $API_KEY" | jq '.data[].id'
```

If that lists models, the endpoint speaks the OpenAI format. Then confirm chat:

```bash
curl -s $BASE_URL/chat/completions -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"ping"}]}' | jq '.choices[0].message.content'
```

For what to expect *beyond* chat (tools, structured outputs, vision, embeddings, streaming usage), see `compatibility.md`.
