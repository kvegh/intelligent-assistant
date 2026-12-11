# Automation intelligent assistant

Documentation, issue evidence and functional tests for the Ansible Automation
Platform (AAP) intelligent assistant. Test source version: **0.0.3**. AutoDeploy
owns the AAP installation and its private configuration; this repository adds
no second deployment playbook or installer.

## Current scope

The user resumed WF5 on 2026-12-10 and requested that the working production
solution be adapted to the selected test AAP. Authorized read-only inspection
identified that reference as **Claude Opus 4.6 through an OpenAI-compatible MaaS
endpoint**. This supersedes this README's earlier Gemini-preservation assumption;
it is reuse of the requested reference, not an independent provider selection.
Actual endpoint, model identifier and protected API key belong in AutoDeploy's
private configuration. Source changes and health probes do not establish that
the adapted solution works through the deployed assistant.

AutoDeploy already passes the provider, endpoint, model, protected API key and
MCP switches to the vendor installer. The separate private companion's older
configuration snapshot is not consumed by that installation path.

## Continuation and recreation

Start with this README and [decision history](design_decisions_history.md), then
retrieve the current public/private AutoDeploy repositories and this project's
private companion through established access. Repository documentation and IaC
are the continuation baseline; old chats, the previous Beads database and a
shared Dolt service are not recreation dependencies. Beads still tracks active
ownership, holds and work; historical approvals do not grant new execution rights.
No fresh-agent or from-scratch recreation was performed by this documentation pass.

The active installation contract is AutoDeploy's existing stage 52, not the
historical manual recipe or the companion's 2026-11-24 snapshot. Its private
`aap_installer_lightspeed_by_deployment` mapping selects only the provider,
endpoint, model, protected API key and two MCP switches for an exact deployment;
other deployments retain shared defaults. Do not infer the selected test backend
from a shared Gemini-default table. Use the existing protected Vault inputs and
operator-established decryption source; no new credential source is selected.

AutoDeploy implementation
[`cc215611fc8e25c94ea8fe339997953a5140d597`](https://github.com/kvegh/aap-autodeploy-configascode/commit/cc215611fc8e25c94ea8fe339997953a5140d597)
provides the native registration repair in
`playbooks/tasks/aap-lightspeed-registration.yml`. Its
[README, Lightspeed model registration](https://github.com/kvegh/aap-autodeploy-configascode/blob/b7bf2291989609b372d8bb156da9e7d9c4400cea/README.md#lightspeed-model-registration)
and [decision history](https://github.com/kvegh/aap-autodeploy-configascode/blob/b7bf2291989609b372d8bb156da9e7d9c4400cea/design_decisions_history.md)
record installation ownership, selected inputs and acceptance. A valid registry
is unchanged by the isolated repair. A full vendor-stage repeat overwrites it,
then the repair restores the missing model and restarts the chatbot; full-stage
repetition is therefore not change-free. Do not repeat installation as a probe.

The next safe step is to reconcile the intended deployment with those current
protected inputs and the test prerequisites below before an authorized test or
change. WF5's earlier AAP-update pause and Google-specific investigation are
superseded by the completed selected-route adaptation; they are not current
blockers. Formal full-project review remains separately deferred. Provider
rotation, unrelated model evaluation and manual host fixes are not implied.
This AAP assistant is separate from the native coding-CLI
[Assistant Team](https://github.com/kvegh/assistant-team); its broker, saved CLI
logins and team roles are not Lightspeed dependencies.

## Confirmed bundle finding

The 2026-12-10 recheck read the unchanged vendor template from the existing
containerized installer bundle **2.7-12.5**. Its collection manifest identifies
`ansible.containerized_installer` 2.7.0. The template still registers an inference
model only for `rhoai`. A local render of its actual registration block produced:

| Provider | Registered inference models | Registered embedding models |
| --- | --- | --- |
| `rhoai` | 1 | 1 |
| `openai` | 0 | 1 |
| `azure` | 0 | 1 |

Template: `roles/ansiblelightspeed/templates/ansible-chatbot-run.yaml.j2`.
SHA256: `0b00d68cbaa2441ab88d9c91659f75bd958ae48d1b1ee86371a8247b3788c658`.

This establishes the bundled-source defect. It does not establish a current
live chatbot query failure. No provider request, inference call, installation,
service restart or configuration change was made during this recheck. See the
[installer issue](issues/installer-bug-chatbot-openai-model-not-registered.md).

The native model-ID input feeds both chat pipelines and the chatbot's
`INFERENCE_MODEL`. Synthetic bare and prefixed IDs remained aligned. The large
manual model-mesh override in the older notes is not an assumed requirement.
The selected reference route and its tool-call behavior passed the bounded
2026-12-10 functional run below. Historical Gemini availability and compatibility
claims are not current test results for that selected route.

## Repair ownership and acceptance boundary

AutoDeploy **0.25.0** publishes the guarded registration repair and owns any
change-triggered chatbot restart. Source publication does not establish deployed
functional acceptance. The checked vendor role exposes model and agent settings, but no full
registration-block override. The documented `ansible.platform` module interface
does not manage that registry. This repository tests the resulting assistant;
it does not introduce another installer or configuration owner.

The deployment acceptance scope includes a real documentation question and a
read-only MCP question through the chatbot. Health checks and source rendering
alone do not establish that behavior. The versioned test below passed those
checks on the selected test installation on 2026-12-10. Offline fixtures alone do not establish deployed behavior.

## Deployed functional test

Run [tests/verify_deployment.yml](tests/verify_deployment.yml) against the
explicitly authorized AAP instance after its assistant/MaaS setup is complete.
Use an existing Ansible Core 2.20 execution environment; only builtin modules
and filters are required. No package or collection installation is part of the
test. Supply these values through the existing protected input mechanism:

| Input | Meaning |
| --- | --- |
| `wf5_aap_url` | Selected AAP HTTPS origin, without credentials or a path |
| `wf5_aap_token` | Existing protected AAP token for the selected test principal |
| `wf5_ca_path` | Optional existing CA bundle when system trust is insufficient |

The principal must be entitled to use Lightspeed and read the selected
Controller objects. The assistant facade requires token scopes `read` and
`write`; that requirement does not itself grant resource permissions. The
verified embedded Lightspeed MCP Controller implementation restricts operations
to HTTP GET through `AllowOnlyMethodsRule(["GET"])`. Confirm that prerequisite
for the target before testing. The separate external AAP MCP server's
`mcp_allow_write_operations` flag does not govern this embedded server, and this
test does not claim that every configured MCP server is read-only. No account,
role grant, token store or service setting is created by the test.

Example, with an existing protected input file:

```sh
ansible-playbook -i localhost, tests/verify_deployment.yml \
  --extra-vars @/path/to/protected-wf5-inputs.yml
```

Use the already approved Vault argument if that file is encrypted. Never put a
password/token directly in command arguments or commit the protected input file.
TLS validation stays enabled; the playbook exposes no TLS-disable switch.

The test submits two fresh assistant prompts without overriding its configured
model/provider:

1. Answer a concrete documentation question about the external AAP MCP
   read-only setting. The answer must contain the correct variable and boolean,
   cite official AAP documentation, and make no live MCP resource call.
2. Call the verified embedded `api_job_templates_list` tool once with string
   arguments `page="1"`, `page_size="3"`. Require its real call/result IDs and
   successful result, then compare the reported total and first three template
   IDs/names with an independent same-principal Controller API read. Another
   read after both prompts detects changes to that reference during the test.

Each HTTP request has a 120-second socket timeout and no automatic retry.
Errors, missing completed-turn evidence, unexpected tools, unmatched results
and incorrect data fail with a nonzero Ansible exit. Success returns
exit 0 and a final `result: PASS` with the three checked outcomes. Protected
inputs, assistant answers and operational object details remain hidden in logs.

The test creates only its two new assistant conversations. It does not read or
delete existing history. If the deployment retains conversation history, remove
these test conversations through its supported UI when no longer needed; the
facade schema does not expose a conversation-delete API. The test launches no
jobs and changes no Controller resources. Its scope is one documented fact,
one real MCP list operation and the configured model route; it is not a general
answer-quality benchmark or a formal full-project review.

### Functional test interface

The installed AAP 2.7 facade accepts JSON at
`/api/lightspeed/v1/ai/streaming_chat/`. Requests contain `query` and
`media_type: application/json`; the deployment's configured model/provider are
retained. Leave request Accept negotiation at its ordinary default: the facade's
DRF renderers accept JSON/browser formats before the view returns its streaming
response. Restricting Accept to `text/event-stream` makes that initial negotiation
fail with HTTP 406. The test still requires an actual SSE response Content-Type
and complete `data: ` JSON records. Error handling
must inspect the stream because an HTTP 200 can contain a backend model error.
Tool events can be carried under `original` when UI tool display is disabled;
MCP calls/results use inner `type: mcp_call`, paired IDs and explicit status.
Raw backend citation records use `doc_url`/`doc_title`; the facade JSON schema
uses `docs_url`/`title`, but does not rename forwarded streaming records.
Native file-search events remain distinct from live MCP calls. Tool discovery
is not accepted as proof that the list operation ran.

The verified production MCP formatter returns one text block. Its output is a
JSON object with one `text` field holding the Controller JSON response body. The
test decodes those two explicit JSON layers and compares the actual tool body
with the independent Controller read, before comparing the model answer. It
rejects an HTTP error hidden inside a successful tool wrapper. The coordinated
live check verified this exact wrapper on the selected test deployment; a
different wrapper still fails explicitly instead of being decoded through a
speculative fallback.

The existing certified AAP configuration modules do not submit assistant
inference requests. `ansible.builtin.uri`, native JSON filters and assertions
cover this supported HTTP interface without a custom client, filter plugin,
streaming framework or additional dependency. The included assertion task file
is reused for both requests. It uses the completed turn's final answer, rather
than joining token events that can include
non-answer status text. Each semantic question requests exactly one json-fenced
code block. Normal surrounding narrative/references are allowed. Native filters
require exactly one block and decode its JSON before the same exact content
checks. This is a test-answer convention, not a structured-output API guarantee;
missing, multiple or malformed blocks fail as answer-format failures. Decoding
and MCP classification have separate protected task labels. A case marker emits
only the source-controlled documentation/controller enum, never response data.

The producer emits `turn_complete` for `response.completed`; incomplete/failed
responses emit `error`. Require one start, completed turn and end, no error, and
a nonempty string final answer. The streamed `truncated: null` field concerns
deprecated conversation-history truncation; it does not establish generation
completion and is not used as that evidence.

Source checks and live test results are recorded separately in the decision
history. The first deployed documentation request returned HTTP 406 before SSE
validation; the second prompt did not run. Version 0.0.2 corrects the diagnosed
client negotiation header. No completed assistant answer, MCP call or deployed
functional acceptance is established by that failed attempt; the upstream
inference outcome was not established from the client result alone.

The corrected 0.0.2 request returned HTTP 200 and a complete error-free SSE
stream, then failed the combined answer-decoding/tool-classification step. The
retained sanitized result did not identify its question, so whether the other
question ran is unknown. A subsequent bounded structural diagnostic confirmed
that decoding the joined token text failed, while the tool data types were
valid. That diagnostic did not test decoding the completed-turn answer field.
Version 0.0.3 keeps separate decoding/classification labels and repairs the test
oracle against the verified producer contract described above. A candidate
live repeat passed the native completion and final-string guards,
then failed JSON decoding. Its question was also not retained. The candidate now
accepts one requested JSON code block within narrative and emits the safe case
marker. No response data is logged; fact/reference, MCP operation/result and
independent Controller comparisons remain strict.

The coordinated 0.0.3 live run passed with exit 0, collected by
2026-12-10 13:18:46 CET. It verified the documentation fact and official reference,
the exact read-only Controller MCP call and actual response body, the model
answer's count/IDs/names, and stable independent API reads before/after. This is
bounded acceptance of those two workflows on the selected test deployment, not
a formal code audit or a general model-quality assessment.

## References

- [Historical manual setup recipe](intelligent-assistant-setup.md)
- [Historical model-ID investigation](issues/gemini-api-model-id-mismatch.md)
- [Historical tool-signature investigation](issues/gemini-thought-signature-breaks-tool-calls.md)
- [Decision history](design_decisions_history.md)
- [AAP 2.7 provider configuration](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/extend-provider_configuration_values)
- [AAP 2.7 platform modules](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/configure-ansible_platform_collection_modules)
- [Google OpenAI-compatible API and model listing](https://ai.google.dev/gemini-api/docs/openai)

API references: [upstream facade schema](https://github.com/ansible/ansible-ai-connect-service/blob/main/tools/openapi-schema/ansible-ai-connect-service.yaml),
[stream framing](https://github.com/ansible/ansible-ai-connect-service/blob/main/ansible_ai_connect/ai/api/model_pipelines/http/pipelines.py),
and [AAP MCP access controls](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/extend-con_about_ansible_mcp_server).
The installed schema/implementation was checked before writing these tests;
upstream `main` alone is not proof of installed compatibility.
