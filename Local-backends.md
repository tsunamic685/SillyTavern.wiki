llama.cpp and KoboldCpp can be used with the **Custom (OpenAI-compatible)** source of Chat Completion, with their own settings. The server applies the chat template of the model.

## Setup

1. Start the server. Use `--jinja` to apply the chat template of the model.
2. In **API Connections**, select **Chat Completion** and **Custom (OpenAI-compatible)**.
3. Enter the endpoint URL, such as `http://127.0.0.1:8080/v1` for llama.cpp or `http://127.0.0.1:5001/v1` for KoboldCpp.
4. Select the **Backend** and connect.

The backend is saved for each URL. Other endpoints never receive its settings, even if the connection is changed by a preset or a connection profile. **Generic** works like in the original SillyTavern.

## What it changes

* **Samplers:** Top K, Min P and Repetition Penalty are shown, and the other samplers of the backend are in **Local Samplers**. They are saved in presets. Some are only sent together with the sampler they depend on, such as the DRY settings with the DRY multiplier.
* **Model Thinking:** turns thinking on or off, if the chat template of the model supports it. With Auto, models don't think when they continue a response. The reasoning effort is sent too, unless thinking is off. For llama.cpp, Minimum is `low` and Maximum is `high`. For KoboldCpp, Minimum is `minimal` and Maximum is `xhigh`, which doesn't limit the thinking to a part of the response length. Additional Parameters can replace it.
* **Tokenizer:** tokens are counted with the tokenizer of the backend, plus an approximate number of tokens that the chat template adds to each message. Logit bias uses the same tokenizer. If the server can't be reached, tokens are counted with another tokenizer and the logit bias is not sent.
* **Media:** images and audio are only sent if the backend reports that its model supports them. Images need a multimodal projector (`--mmproj`).
* **API key:** the tokenizer and media requests use the same key as other requests. If a key was chosen for the connection, it's only sent to that endpoint.
* **Continue:** llama.cpp doesn't repeat the message when streaming is off.

**Additional Parameters** still replace all other settings.

## Limitations

* KoboldCpp ignores the frequency penalty for Chat Completion.
* A grammar is not sent together with function calling or structured output.
* Banned strings are only available with KoboldCpp. Use the logit bias with llama.cpp.
* If KoboldCpp stops while it streams a response, the response looks finished, because it ends its streams by closing the connection.
* The sampler order can only be changed with Additional Parameters.

Developed with llama.cpp b12847 and KoboldCpp 1.125.1. Older versions may not support everything.
