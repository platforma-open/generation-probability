---
"@platforma-open/milaboratories.generation-probability.block": patch
"@platforma-open/milaboratories.generation-probability.workflow": patch
"@platforma-open/milaboratories.generation-probability.model": patch
"@platforma-open/milaboratories.generation-probability.ui": patch
"@platforma-open/milaboratories.generation-probability.kind": patch
---

- Scoring requests memory from the size of its input instead of a fixed 4 GiB or a 32 GiB ceiling, so large clonotype sets no longer run out of memory
- A step that runs out of memory now retries up to twice, each time with double the memory
- Small bug fixes and improvements
