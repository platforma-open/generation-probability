---
"@platforma-open/milaboratories.generation-probability.block": patch
"@platforma-open/milaboratories.generation-probability.workflow": patch
"@platforma-open/milaboratories.generation-probability.model": patch
"@platforma-open/milaboratories.generation-probability.ui": patch
"@platforma-open/milaboratories.generation-probability.kind": patch
---

The scoring pipeline sizes memory from the input and removes the 32 GiB cap on scoring. On supported queues, the scoring job can retry twice after an out-of-memory failure, doubling memory each time.
