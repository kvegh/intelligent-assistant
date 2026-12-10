# Design decisions history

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
