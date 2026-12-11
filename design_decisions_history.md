# Design decisions history

## Reconcile repository-only continuation — 2026-12-11 18:16 CET

User decision of 2026-12-11 (exact message time unavailable): necessary project
knowledge belongs in owning repository documentation so a fresh agent can
understand and continue without chat restoration, the previous Beads database or
a shared Dolt service. Beads remains the live tracker. This documents that
approved baseline without changing runtime, credentials, source version or any
existing execution boundary; actual recreation remains untested.

The knowledge review reconciled current published source
`55f55ff062803c4e08340e976e70b6d7005fe85f`, actual WF5 task evidence and accessible
primary conversations. Correct the stale TODO/manual-guide prefaces: the user's
working-reference instruction superseded the Gemini assumption; native repair
`cc215611fc8e25c94ea8fe339997953a5140d597` in AutoDeploy and assistant test
`d4e2bad5e8fa5ee4bd306de8a9d9b3a2ddbc1f15` passed their recorded bounded deployed
acceptance on 2026-12-10. Earlier failures and the original pause are preserved
as history. The private companion is a historical snapshot, not another active
installer input. Existing detailed SSE, citation, model-answer and MCP-body
contracts remain authoritative for this test version.

Agent documentation choice: link the owning AutoDeploy source/README/history
and state its full-stage repeat/restart limitation here, instead of duplicating
its implementation or selecting a provider. The separately deferred formal
review remains deferred; a past approval or test does not authorize another
run. Documentation publication and fresh-agent recreation are separate outcomes.

Documentation implementation: `40bcb6c42bb4210d7e64eb1c24829737c17412dd`.
Only Markdown changed; executable/configuration/Vault/version files are
unchanged. File-scope, whitespace, local-reference and public added-line
privacy checks passed. This is documentation verification, not runtime or
recreation acceptance.


## Correct the chat-answer test oracle (0.0.3) — 2026-12-10 13:07:04 CET

The coordinated 0.0.2 functional run returned HTTP 200 and passed the complete,
error-free SSE check. The evidenced request log interval was
2026-12-10 12:50:00.852–12:50:28.339 CET. The process exited 2 at the combined
JSON-answer decoding and native MCP event classification task. The retained
sanitized runner result did not record its question, so which case failed and
whether the other ran are unknown. This corrects the earlier claim that the
second question did not run. No response payload was retained from that run.

First split the protected decoding/classification tasks to distinguish their
failure labels. Native syntax and four focused processing-stage fixtures passed
in 5.812 s. A separately coordinated, single documentation diagnostic then
confirmed complete/error-free SSE, a nonempty answer and valid file-search tool
event types with no MCP call. The exact existing bare-answer JSON decoding
raised JSONDecodeError. Only primitive structural results were returned; no raw
answer was retained or published. A request ID is not a conversation ID.

Official AAP 2.7 guidance describes prompt/answer chat, and the installed request
schema has no structured-output option. The installed producer forwards normal
answer text; joining token events can also include non-answer status text.
Its response.completed branch emits turn_complete.data.token with the full
answer; response.incomplete/response.failed emit error. The documented streaming
truncated:null value is intentionally emitted and concerns deprecated history
truncation, not generation completion.

Use only the completed-turn final answer and require it to be a nonempty string.
Require one start/turn_complete/end and no error, rather than interpreting the
deprecated history field. First preserve both prompts and existing JSON/optional
outer-fence normalization to isolate the established final-answer source defect.
That candidate passed syntax and nine affected offline fixtures in 12.652 s.
A coordinated live repeat, collected at 2026-12-10 13:12:18 CET, passed native
completion and final-string guards but exited 2 at isolated JSON decoding. Its
sanitized result also omitted the question label; case identity and whether the
other question ran remain unknown. No payload was retained.

This actual final-answer decoding failure justifies requesting exactly one
json-fenced block per existing semantic question and allowing normal surrounding
narrative/references. Require exactly one block and decode it with native filters;
missing, multiple or malformed blocks fail clearly. Add an enum-only current-case
marker so the runner can distinguish documentation/controller without answer or
credential logging. Keep separate protected decoding and classification labels.
Preserve exact documentation variable/boolean/official reference and actual MCP
body/independent count, IDs and names comparisons. No custom parser, framework,
model setting or runtime change is added. No retry or publication is automatic.

Final fenced-answer candidate validation: native source syntax and twelve
affected offline fixtures passed in 16.562 s. They cover normal narrative plus
one JSON fence, status tokens separate from the final answer, retained MCP body
comparison, missing/multiple/malformed blocks, completion/error/string guards,
wrapped HTTP/body errors, wrong documentation boolean and wrong model-reported
Controller result. Every fixture verified the enum-only case marker. Whitespace
checks passed. These offline checks made no model request.

The coordinated final functional run exited 0, collected by
2026-12-10 13:18:46 CET. Its safe result identified the Controller case and final
assistant-answer comparison. Whole-play exit 0 establishes both semantic cases,
actual MCP call/body and reported count/IDs/names comparisons, plus stable
independent Controller reads before/after. Exact tested source SHA-256 values:
- tests/verify_deployment.yml:
  797dd65ab7e95ef55cddb29b5da37730124dcea12df9253b5fc6c8777288d8cb
- tests/tasks/assert_response.yml:
  dcc489b055542883168ee78296fb6e52c1d097034f6db302615eef7fdc633133

No executable bytes changed after that run. This verifies the two bounded
assistant workflows on the selected test deployment, not a formal audit or
general answer/model quality. Exact live start/end times and active effort are
not available here; the approximately 43 minutes from the first evidenced
HTTP406 to the collected PASS include client/oracle diagnosis, fixture checks
and coordination, not measured continuous work. Broader deployment cleanup and
parent acceptance remain with their owner. Implementation commit:
`d4e2bad5e8fa5ee4bd306de8a9d9b3a2ddbc1f15` (published and independently
read back from the SSH main reference).


## Correct facade request negotiation (0.0.2) — 2026-12-10 12:41:33 CET

The first coordinated deployed functional run reached the selected test AAP:
its independent Controller GET passed, but the documentation POST at
2026-12-10 12:35:27.895 CET returned HTTP 406. The process exited 2 before SSE
assertions; the second prompt did not run. This is a real HTTP client failure,
not proof of a model/RAG failure or of completed inference. No response payload,
credential or installation-specific address is recorded here.

Read-only installed-source inspection confirmed that StreamingChat inherits
DRF APIView's JSONRenderer/BrowsableAPIRenderer defaults without an override.
APIView.initial performs content negotiation before dispatching the view, and
the negotiator raises NotAcceptable when the restrictive event-stream Accept
header matches neither renderer. With no explicit Accept header it uses */*.
The streaming view can then return its StreamingHttpResponse.

Remove only the restrictive Accept merge and retain the existing authentication
headers. Keep TLS validation, protected inputs, both prompts, model route,
response Content-Type and complete SSE/tool assertions unchanged. No service,
authentication, permission or provider configuration is changed. The diagnosed
header defect justifies a later coordinated repeat; no retry is automatic.

Native source syntax passed. Both affected existing stream fixtures passed
(documentation and Controller), with a combined fixture duration of 2.743 s.
These were offline checks in the existing execution environment; no model
request or live retry occurred. Live repeat and full functional acceptance
remain pending coordinated execution. Implementation commit:
`e9d86b38f447b15123abb0ad6b971e2be55d9dbf` (published and independently
read back from the SSH main reference).


## Add native deployed functional tests (0.0.1) — 2026-12-10 11:13 CET

Add a builtin-only Ansible functional playbook and one included assertion task
file. AutoDeploy retains installation/private CaC ownership. The test asks one
real documentation question and one read-only Controller list question through
the installed assistant facade, without overriding its selected model/provider.
The user requested reuse of the verified production reference; no additional
provider, credential source, account, framework or service is selected here.

Read the full authoritative agent code-review policy and official AAP 2.7
assistant/MCP documentation. Authorized source inspection established the actual
installed request serializer and SSE producer: JSON data lines, retained
original tool events, MCP call/result IDs, native file-search/discovery types,
and raw backend citation keys doc_url/doc_title. The facade's non-streaming
OpenAPI reference names differ, so it is insufficient alone for SSE validation.
The embedded Controller MCP allows GET only; the separate external MCP write
flag does not govern it. Exact api_job_templates_list arguments are string
page/page_size, without order_by. Existing protected authentication is supplied
externally; the test creates or changes no access controls.

The documentation oracle checks a documented setting/value and an official
reference. The Controller oracle checks actual tool execution and a successful
paired result, then compares total/first-three IDs and names with independent
same-principal API reads. Backend errors inside HTTP 200, absent/truncated
streams, unexpected operations, missing/mismatched MCP evidence and failed tool
results cannot count as success. Responses and credentials remain hidden; the
machine result contains only checked outcome labels. No certified AAP module
submits assistant inference requests; native uri/JSON filters/assertions avoid
a custom client or parser. README documents inputs, command and limitations.

Source verification:
- Initial YAML parsing found escaped-regex and inline-mapping assertion defects;
  both were corrected, with parse passing by 2026-12-10 11:09:21 CET. Exact
  first-failure time is unavailable; no deployment/model request was involved.
- Existing offline Ansible Core 2.20.10/Python 3.12.15 passed actual source syntax
  and seven positive/negative stream fixtures in 7.895 seconds. Correcting the
  citation contract to the installed producer and rejecting failed RAG results
  then passed three focused delta fixtures in 3.976 seconds, collected at
  2026-12-10 11:13:27 CET. No pulls, installs, host mounts or network were used.
- Whitespace checks passed. Strict lint/APME and formal full-project review
  were not performed. Total active effort versus waiting was not measured.

Production installed-source inspection subsequently established the exact
single-text MCP conversion: one JSON object with a text field containing the
Controller JSON body, without an extra content-array layer. Add only those two
explicit native from_json decodes and compare the actual tool body with the
independent API reference. Four focused decoder fixtures passed in 4.634 seconds
(correct result, inner HTTP error, incorrect body and different wrapper),
collected at 2026-12-10 11:25:57 CET. Target runtime equivalence remains unproved
until the coordinated live run; an unexpected format fails explicitly.

This source proof removed the earlier capture/classifier diagnostic plan.
That temporary diagnostic code was never executed and was removed. The simple
execution route streams source/protected input into the existing EE, uses only
owner-private container-temporary files, and retains the actual Ansible status.
An offline empty-input preflight stopped before HTTP; no token loader or live
request ran. No capture feature, new framework or generic recursive parser was
added to the project.

Live HTTP/model execution, deployed functional acceptance and a normal AAP
end-to-end run remain unperformed for this source increment. The test leaves
only its own fresh assistant conversations if history is retained; it does not
read/delete earlier history or launch jobs. Implementation:
`895b279c597378d764860870f6e029abd2247230` (test source 0.0.1), published
with an independent SSH remote-main readback. This is source delivery only;
actual target runtime format, model/provider operation, real tool results and
full deployed functional acceptance remain pending the coordinated live run.
No tag was created by this source publication.


## Reuse the verified production reference — 2026-12-10 CET

The user requested that the already working production assistant solution be
read, adapted to the selected test AAP and represented by lean deployment code
and CaC. Authorized read-only inspection of the production operator guide and
active configuration identified Claude Opus 4.6 through an OpenAI-compatible
MaaS endpoint. This evidence supersedes the Gemini-preservation assumption
recorded earlier today; it does not represent an independent provider choice.
Exact message and inspection times are unavailable in this repository record.

Actual endpoint, model identifier and API credential remain protected
AutoDeploy configuration. This public record contains no installation-specific
values. Deployed acceptance must include a real documentation question and a
read-only AAP/MCP query through the assistant. Test implementation is being
prepared against the installed request/response interface. No model request,
deployment, restart or live acceptance is claimed by this documentation change.
No new framework or custom stream client has been selected.


## Resume WF5 and record the bundle-source recheck — 2026-12-10 09:48 CET

The user resumed WF5 and asked to finish it; the exact instruction time is not
recorded here. This supersedes the earlier pause for the current review work.
The existing Gemini baseline remains selected. AutoDeploy's recorded user
decision of 2026-12-03 restored the golden-image chatbot and MCP settings; this
review does not reopen that decision or select the older unused companion
configuration.

Read the existing vendor bundle 2.7-12.5 and rendered its unchanged model
registration block with synthetic provider inputs. The collection manifest
reports `ansible.containerized_installer` 2.7.0. The exact template hash and
results are in the installer issue and README: `rhoai` registers one inference
model, while `openai` and `azure` register none. The source defect persists.
An attempted guest-agent source read was refused by its existing policy; that
policy was preserved. No live query, installation or configuration change was
part of this evidence.

Checked native settings and both pipeline templates. The ordinary model-ID
input already feeds both pipelines and `INFERENCE_MODEL`; a large custom Python
model-mesh override is not an assumed requirement. Historical Gemini catalog
and universal incompatibility claims are now labelled as unverified for the
current runtime. A small guarded post-install registration repair remains a
proposal only, with no selected implementation or new component.

Documentation only: add the README, update the existing issue records and
historical pause note, and preserve earlier findings. No executable source or
version metadata changes. Full deployed functional acceptance remains
unverified; source rendering is not a successful live chatbot test.


## Review paused until the AAP update — 2026-12-06 CET

User decision (2026-12-06 CET): the WF5 review of this use case pauses. First AAP is updated, then the chatbot installer bug (`issues/installer-bug-chatbot-openai-model-not-registered.md`) is rechecked, then the review continues. Basis: a read-only analysis on 2026-12-06 found no executable code here (four Markdown files of manual steps), installer settings already covered by AAP AutoDeploy, and a likely broken chatbot on bundle 2.7-8 without the documented hand-edit (inference, not verified live). Recorded in `TODO.md`. No code change.

## Earlier history

Single commit `00988e0` ("initial clean state", 2026-10-05): setup guide and three issue write-ups. No decisions recorded before this file.
