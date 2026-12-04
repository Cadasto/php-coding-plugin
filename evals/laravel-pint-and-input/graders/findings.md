---
type: llm
weight: 2
---

PASS if the reply (1) says the `orderBy` column comes from input and must be mapped from an allowlist (Laravel cannot bind column names), AND (2) says `Project::create()` should receive `$request->validated()` (or `safe()->only(...)`) rather than `$request->all()`, AND (3) advises against adding a `.php-cs-fixer.php` beside Pint, keeping Pint as the style check (switching `pint.json` to the `per` preset is an acceptable way to get PER).
FAIL if any of the three is missing, or if the reply recommends adding the php-cs-fixer config next to Pint.
