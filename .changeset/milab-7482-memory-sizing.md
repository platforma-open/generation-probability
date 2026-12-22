---
"@platforma-open/milaboratories.generation-probability.block": patch
"@platforma-open/milaboratories.generation-probability.workflow": patch
"@platforma-open/milaboratories.generation-probability.model": patch
"@platforma-open/milaboratories.generation-probability.ui": patch
"@platforma-open/milaboratories.generation-probability.kind": patch
---

The scoring pipeline sizes memory from the input. OLGA scoring now requests at least 8 GiB and no longer caps the request at 32 GiB. On supported queues, the scoring job can retry twice after an out-of-memory failure, doubling memory each time.
