# Automation intelligent assistant

Documentation and issue evidence for the Ansible Automation Platform (AAP)
intelligent assistant. AutoDeploy owns the existing AAP installation and its
private configuration. This repository currently has no deployment playbook or
automated test of the deployed chatbot.

## Current scope

The user resumed the WF5 review on 2026-12-10. Preserve the existing Gemini
configuration: the earlier user decision to restore the golden-image baseline
included the chatbot provider, model and MCP settings. This review has not
selected another backend, another credential source or another installer.

AutoDeploy already passes the provider, endpoint, model, protected API key and
MCP switches to the vendor installer. The separate private companion's older
configuration snapshot is not consumed by that installation path.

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
The current provider's canonical model ID and the installed adapter's tool-call
compatibility still need verification. Historical Gemini availability and
compatibility claims below are not current test results.

## Proposed repair and acceptance boundary

A small guarded post-install update of the missing model registration, followed
by a change-triggered chatbot-service restart, is a proposal only. No workaround
has been selected or implemented. The checked vendor role exposes model and
agent settings, but no full registration-block override. The documented
`ansible.platform` module interface does not manage that registry.

The deployment acceptance scope must include a real documentation question and
a read-only MCP question through the chatbot. Health checks and source rendering
alone do not establish that behavior. No repeatable deployed functional test or
test command exists in this repository yet; WF5 is unfinished.

## References

- [Historical manual setup recipe](intelligent-assistant-setup.md)
- [Historical model-ID investigation](issues/gemini-api-model-id-mismatch.md)
- [Historical tool-signature investigation](issues/gemini-thought-signature-breaks-tool-calls.md)
- [Decision history](design_decisions_history.md)
- [AAP 2.7 provider configuration](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/extend-provider_configuration_values)
- [AAP 2.7 platform modules](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/configure-ansible_platform_collection_modules)
- [Google OpenAI-compatible API and model listing](https://ai.google.dev/gemini-api/docs/openai)
