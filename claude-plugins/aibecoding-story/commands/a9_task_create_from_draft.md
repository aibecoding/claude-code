---
description: Turn a draft feature description into a full story entry in TASKS.md.
argument-hint: [draft-feature-id]
---

Based on the draft feature "$ARGUMENTS" description from TASKS_DRAFT.md,
create an actual feature entry in TASKS.md.
Be brief but include everything necessary in the feature description.

Examine the available code and, if necessary, incorporate information derived from the code—and relevant to the subject matter—into the story being created.

Before creation of non-trivial feature descriptopn: State the most load-bearing assumption being made and the single biggest gap or risk in the specification. 


The feature should be described in TASKS.md file in such a way that readers can obtain comprehensive information about the feature, its functionality, implementation details, and architecture.

Append a Notices section to the feature descripton if you consider it appropriate:
---
**Notices**
- [overall quality of the task] There should be information regarding the overall readiness of the feature description for implementation.
- [assumption] I used X because Y — say so if you need Z instead
- [gap] No handling for case W — intentional?
- [risk] This will break if V — worth addressing?
- [suggestion] I believe this code should be added to A class, not B one.
- [redundant] If you are discarding any information that was provided in TASKS_DRAFT.md, explain why you did so.



For example, the feature description in TASKS.md file might consist of sections such as these.
--- 

### FEAT-04: Text utility function to remove spaces and empty lines
**Description**:

**Function Signature**:

**Use Cases**:

**Example Usage**:

**Implementation Notes**:

**Acceptance criteria**:

**Notices**
