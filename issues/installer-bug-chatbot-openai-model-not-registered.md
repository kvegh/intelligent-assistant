# AAP 2.7 Installer Bug: Inference Model Not Registered for non-RHOAI Providers

## Summary

The AAP 2.7 containerized installer fails to register the inference model in the llama-stack configuration when `lightspeed_chatbot_default_provider` is set to `openai` or `azure`. Only the `rhoai` provider gets a model registered. This causes the chatbot to return "Model not found" errors on every query, despite all containers running and the gateway reporting the Lightspeed service as healthy.

## Affected Version

- AAP containerized installer bundle 2.7-8: original runtime report.
- Bundle 2.7-12.5: unchanged-template source reproduction on 2026-12-10; the subsequently repaired selected route passed bounded functional tests.
- `ansible.containerized_installer` collection shipped with the above

## Bundle recheck — 2026-12-10 09:48 CET

Read the template from the existing vendor bundle 2.7-12.5 without changing it.
The bundled collection manifest reports `ansible.containerized_installer` 2.7.0.
Template SHA256:
`0b00d68cbaa2441ab88d9c91659f75bd958ae48d1b1ee86371a8247b3788c658`.

An isolated Jinja/YAML render of the actual `registered_resources.models` block
registered one inference model for `rhoai` and none for `openai` or `azure`.
All three renders retained one embedding model. The same provider-only
conditional is therefore present in this newer bundle.

This result is source evidence, not a live chatbot failure or installer test.
The installed configuration was not read: the attempted guest-agent source
inspection was refused by its existing execution policy, which was preserved.
The bundle artifact supplied the source reproduction instead. No provider
catalog or inference request, configuration change or restart occurred.

The checked native installer settings do not expose the full registration block.
Its ordinary model-ID input already feeds the chatbot and both chat pipelines.
A minimal guarded post-install registration repair remains a proposal; neither
that repair nor the older manual workaround below was selected or applied by
this recheck. Live model-ID, adapter and MCP behavior remain unverified. See the
[current scope and acceptance boundary](../README.md).

## Current resolution boundary — 2026-12-11 CET

The recheck above describes what was known at 09:48 CET, before implementation.
AutoDeploy 0.25.0 subsequently implemented a guarded native post-install repair
and the selected test route passed real documentation and Controller MCP
workflows on 2026-12-10. See [current ownership and evidence](../README.md).
The vendor template defect remains in the checked bundle; it is not an open
requirement for another installer here. The isolated repair preserves a valid
file, while a full vendor-stage repeat overwrites and repairs it and restarts
the chatbot. Later-bundle behavior needs its own source/runtime evidence.
The generic manual workaround below remains historical.

## Historical runtime symptoms (original report)

- The chat bubble appears in the AAP UI (may require a hard browser refresh after initial install).
- The Lightspeed gateway status shows `status: good`.
- All four Lightspeed containers are running (`ansible-lightspeed`, `ansible-lightspeed-chatbot`, `ansible-lightspeed-mcp-controller`, `ansible-lightspeed-mcp-lightspeed`).
- The chatbot returns no answers. The RAG search API returns:
  ```json
  {
    "response": "Model not found",
    "cause": "Model with ID <model_id> does not exist"
  }
  ```
- The chatbot container logs show `404` responses on `/v1/query` and `/v1/streaming_query` endpoints.
- Container environment variables (`INFERENCE_MODEL`, `OPENAI_BASE_URL`, `OPENAI_API_KEY`) are all correctly set.

## Root Cause

The installer role template at:

```
roles/ansiblelightspeed/templates/ansible-chatbot-run.yaml.j2
```

wraps the inference model registration in a `rhoai`-only conditional:

```jinja2
registered_resources:
  models:
{% if lightspeed_chatbot_default_provider == "rhoai" %}
    - metadata: {}
      model_id: {{ lightspeed_chatbot_default_provider }}/${env.INFERENCE_MODEL}
      provider_id: {{ lightspeed_chatbot_default_provider }}
      provider_model_id: null
{% endif %}
    - metadata:
        embedding_dimension: 768
      model_id: sentence-transformers/all-mpnet-base-v2
      ...
```

When `lightspeed_chatbot_default_provider` is `openai` or `azure`, the inference model entry is completely skipped. The llama-stack configuration contains only the embedding model, and all inference requests fail with "Model not found".

## Expected Behavior

The template should register the inference model for all supported providers. The `rhoai`-only conditional should be removed. For the `openai` and `azure` providers, `provider_model_id` should be explicitly set (the `null` fallback only works for `rhoai` because its provider does not validate models against an API endpoint list):

```jinja2
registered_resources:
  models:
    - metadata: {}
      model_id: {{ lightspeed_chatbot_default_provider }}/${env.INFERENCE_MODEL}
      provider_id: {{ lightspeed_chatbot_default_provider }}
{% if lightspeed_chatbot_default_provider == "rhoai" %}
      provider_model_id: null
{% else %}
      provider_model_id: ${env.INFERENCE_MODEL}
{% endif %}
      model_type: llm
    - metadata:
        embedding_dimension: 768
      model_id: sentence-transformers/all-mpnet-base-v2
      ...
```

Note: The `openai` provider type (`remote::openai`) validates the model against the provider's `/models` endpoint during startup. When `provider_model_id` is `null`, llama-stack falls back to using `model_id` (which includes the provider prefix, e.g. `openai/gpt-4o`) for validation, causing a mismatch against the API's model list (which returns just `gpt-4o`). Setting `provider_model_id` explicitly avoids this.

## Historical manual workaround

The following procedure is retained from the earlier investigation. It is not
the selected or implemented WF5 automation. A fresh live test must establish
which changes are necessary for the actual provider and installer version.

**Step 1** — Back up the original config:

```bash
cp <lightspeed_data_dir>/etc/chatbot/ansible-chatbot-run.yaml ~/ansible-chatbot-run.yaml.backup
```

**Step 2** — Edit the bind-mounted config file on the AAP host:

```
<lightspeed_data_dir>/etc/chatbot/ansible-chatbot-run.yaml
```

Add the inference model entry under `registered_resources.models`, **before** the existing embedding model entry:

```yaml
registered_resources:
  models:
    - metadata: {}
      model_id: openai/${env.INFERENCE_MODEL}
      provider_id: openai
      provider_model_id: ${env.INFERENCE_MODEL}
      model_type: llm
    - metadata:
        embedding_dimension: 768
      model_id: sentence-transformers/all-mpnet-base-v2
      ...
```

Replace `openai` with `azure` if using the Azure provider.

The `provider_model_id` must match the model ID as returned by your LLM provider's `/models` endpoint. For standard OpenAI and Azure endpoints, this is the bare model name (e.g. `gpt-4o`). For non-standard endpoints (e.g. Google Gemini), see the separate Gemini compatibility document.

**Step 3** — Restart the chatbot:

```bash
systemctl --user restart ansible-lightspeed-chatbot.service
```

**Do not re-run the installer** after applying the workaround — the buggy template will overwrite the fix.

## Diagnosis Path

1. Gateway status API (`/api/gateway/v1/status/`) shows Lightspeed as healthy — this is misleading; the gateway only checks service registration, not model availability.
2. Chatbot container logs show `404` on `/v1/query` and `/v1/streaming_query` — these are the symptom.
3. Container environment variables are all correctly set — the installer handles those properly regardless of provider.
4. The llama-stack config (`ansible-chatbot-run.yaml`) under `registered_resources.models` lists only the embedding model — this is the root cause.
5. The installer template (`ansible-chatbot-run.yaml.j2`) wraps the inference model registration in a `rhoai`-only conditional — this is the bug.
