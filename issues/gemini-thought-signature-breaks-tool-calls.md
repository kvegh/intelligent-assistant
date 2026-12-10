# Gemini 3.x Models: thought_signature Breaks Tool/Function Calling in Intelligent Assistant

## Status — 2026-12-10

This file preserves an earlier runtime investigation. The original observation
time and exact adapter revision are not established here. Current model
availability and the installed AAP adapter's signature handling were not tested
in the bundle-source recheck. The current [Google compatibility guide](https://ai.google.dev/gemini-api/docs/openai)
documents thought-signature support; that does not prove that the installed AAP
adapter preserves it. Keep the approved Gemini baseline until evidence and an
actual user decision justify a change. See the [current scope](../README.md).

## Historical summary

The earlier investigation reported missing `thought_signature` fields during Gemini 3.x function-result round trips through the installed llama-stack OpenAI adapter. MCP queries reportedly failed with HTTP 400, while documentation queries succeeded. This is a historical report, not a current test of all Gemini models or adapter versions.

The earlier report claimed that all Gemini 2.5 models were deprecated and no available Gemini model could perform tool calls through llama-stack. Those blanket availability and compatibility claims are unverified now and must not be used as current conclusions.

## Configuration reported earlier

- Any Gemini 3.x model used via the OpenAI-compatible endpoint (`generativelanguage.googleapis.com`)
- `lightspeed_chatbot_default_provider=openai`
- AAP 2.7 containerized deployment

## Historical symptoms

- Plain questions answered via RAG/knowledge_search work correctly.
- Any query that triggers MCP tool calls (job status, inventory lookups, etc.) fails with:
  ```
  Error code: 400 - Function call is missing a thought_signature in functionCall parts.
  This is required for tools to work correctly. Please refer to
  https://ai.google.dev/gemini-api/docs/thought-signatures for more details.
  ```
- The chatbot container logs show `500` on `/v1/query` and the full traceback ends with:
  ```
  RuntimeError: OpenAI response failed: Error code: 400 - [{'error': {'code': 400,
  'message': 'Function call is missing a thought_signature in functionCall parts...'}}]
  ```

## Earlier diagnosis

Gemini 3.x models include thinking capabilities. When the model returns a function/tool call, the response includes a `thought_signature` field. The Gemini API requires this field to be included in the subsequent request that provides the function result. This is a round-trip protocol requirement documented at https://ai.google.dev/gemini-api/docs/thought-signatures.

llama-stack's OpenAI provider adapter (`remote::openai`) does not preserve or forward the `thought_signature` field when relaying tool call results back to the API. The field is silently dropped, causing the Gemini API to reject the follow-up request.

The earlier report attributed the failure to its llama-stack adapter. Applicability to the current installed adapter must be verified.

## Previously reported model results

| Model | RAG queries | Tool calls (MCP) | Historical status |
|---|---|---|---|
| `gemini-3.7-flash` | Works | Fails (thought_signature) | Available |
| `gemini-3.1-pro-preview` | Works | Fails (thought_signature) | Available |
| `gemini-2.5-pro` | N/A | N/A | Deprecated (404) |
| `gemini-2.5-flash` | N/A | N/A | Deprecated (404) |

The earlier analysis extrapolated the result to all available 3.x models. That inference was not retested in the current recheck.

## Historical workaround: switch to a non-Gemini model

The earlier workaround proposed changing provider. No such change is selected by the current review. The examples below are historical alternatives, not verification of current availability, support or compatibility:

- **vLLM** with an open model (e.g. Llama, Mistral)
- **Red Hat AI Inference Server** (RHAIS)
- **Azure OpenAI** with GPT models
- **Any OpenAI-compatible endpoint** that supports function calling

### How to Switch Models

Two files on the AAP host need to be changed (both are bind-mounted into containers):

#### 1. Chatbot llama-stack config

File: `<lightspeed_data_dir>/etc/chatbot/ansible-chatbot-run.yaml`

Change the inference model entry under `registered_resources.models`:

```yaml
registered_resources:
  models:
    - metadata: {}
      model_id: <provider>/<model_name_from_api>
      provider_id: <provider>
      provider_model_id: <model_name_from_api>
      model_type: llm
```

- `<provider>` matches `lightspeed_chatbot_default_provider` (e.g. `openai`)
- `<model_name_from_api>` is the model ID as returned by the provider's `/models` endpoint

If using the Gemini API, model IDs have a `models/` prefix (e.g. `models/gemini-3.7-flash`). Standard OpenAI endpoints use bare names (e.g. `gpt-4o`). See `gemini-api-model-id-mismatch.md` for details.

#### 2. Lightspeed-core settings

File: `<lightspeed_data_dir>/etc/lightspeed_settings.py`

Append or update the `ANSIBLE_AI_MODEL_MESH_CONFIG` override. The `model_id` value must match the `<model_name_from_api>` used in step 1:

```python
ANSIBLE_AI_MODEL_MESH_CONFIG = "{'ModelPipelineChatBot': {'provider': 'http', 'config': {'inference_url': 'https://<AAP_HOSTNAME>:8449', 'model_id': '<model_name_from_api>', 'enable_health_check': True, 'mcp_servers': [{'name': 'mcp::aap-controller', 'type': 'controller'}, {'name': 'mcp::aap-lightspeed', 'type': 'lightspeed'}]}}, 'ModelPipelineStreamingChatBot': {'provider': 'http', 'config': {'inference_url': 'https://<AAP_HOSTNAME>:8449', 'model_id': '<model_name_from_api>', 'enable_health_check': True, 'mcp_servers': [{'name': 'mcp::aap-controller', 'type': 'controller'}, {'name': 'mcp::aap-lightspeed', 'type': 'lightspeed'}]}}}"
```

If switching to a completely different LLM endpoint, also update:
- `lightspeed_chatbot_model_url` in the installer inventory
- `lightspeed_chatbot_model_api_key` in the installer inventory
- Re-run the installer, or manually update the chatbot container's environment variables

#### 3. Restart both services

```bash
systemctl --user restart ansible-lightspeed-chatbot.service ansible-lightspeed.service
```

The chatbot takes approximately 60 seconds to fully initialize.

#### 4. Verify

Check for successful startup:

```bash
podman logs --tail 5 ansible-lightspeed-chatbot
# Should show: "Application startup complete."
```

Test a tool-calling query in the UI (e.g. "what is the status of the latest job") to confirm MCP tools work.

## Adapter behavior that must be verified

For the reported protocol path, the adapter must preserve Gemini's thought-signature data. The earlier investigation identified these requirements:

1. Preserve the `thought_signature` field from the model's function call response
2. Include it in the subsequent request that provides the function result

A current functional test must establish whether the installed adapter meets these requirements. No present-day blanket incompatibility conclusion follows from this historical record.
