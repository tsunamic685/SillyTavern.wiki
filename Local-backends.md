llama.cpp and KoboldCpp work under **Chat Completion → Custom (OpenAI-compatible)** with their own samplers, tokenizer, and server-side chat templates.

## Setup

1. Start the backend (`--jinja` for llama.cpp chat templates).
2. In **API Connections**, choose **Chat Completion** → **Custom (OpenAI-compatible)**.
3. Enter the endpoint URL (e.g. `http://127.0.0.1:8080/v1` or `http://127.0.0.1:5001/v1`).
4. Pick the **Backend** and connect.

Backend selection is stored per endpoint URL, so switching presets or connection profiles won't send local parameters to other servers. **Generic** behaves like upstream.

## What it changes

* **Samplers:** exposes Top K, Min P, Repetition Penalty, and backend-specific **Local Samplers** (saved in presets). Dependent parameters (e.g. DRY sub-settings) are only sent when their parent sampler is active.
* **Model Thinking & effort:** toggles thinking for templates that support it (Auto disables thinking on continue). Reasoning effort is forwarded unless thinking is off (`min`/`max` map to `low`/`high` on llama.cpp and `minimal`/`xhigh` on KoboldCpp).
* **Tokenizer & logit bias:** uses the backend's tokenizer (plus per-message template overhead), falling back to the default tokenizer and omitting logit bias if unreachable.
* **Media:** checks model vision/audio support (`--mmproj` required for images).
* **Auth:** tokenizer and capability checks reuse the connection's API key.
* **Continue:** strips duplicated assistant prefill on non-streamed llama.cpp responses.

**Additional Parameters** still override everything.

## Limitations

* KoboldCpp ignores `frequency_penalty` in Chat Completion.
* Grammars aren't sent alongside tool calling or structured outputs.
* Banned strings are KoboldCpp-only (use logit bias on llama.cpp).
* KoboldCpp ends streams by closing the connection, so mid-stream aborts look like normal finishes.
* Sampler order can only be changed via Additional Parameters.

Tested against llama.cpp b12847 and KoboldCpp 1.125.1.
