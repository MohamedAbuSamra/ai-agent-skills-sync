---
name: vue-locale-frontend
description: >-
  Vue frontend bar for a multi-locale app. Use when adding UI copy, formatting
  money, or writing new TypeScript in a Vue app that ships several languages.
---

# Vue locale frontend

Read the nearest layer note before editing that layer. These rules apply on top of it.

## Copy

- No hardcoded user-facing strings. Use `$t()` / `t()`.
- Add every new key to every shipped locale in the same change as the UI, then run the project's i18n sync and validate scripts.
- Dates in the UI use the i18n date formatter, not `toLocaleDateString()`.
- Developer-only debug UI is the exception.

## Money

- Import currency helpers from one barrel only. Display with the shared format function.
- The ISO code comes from the current settings. Do not hardcode a currency code in a template.
- Icons and dropdowns come from that same currency module.
- Point-of-sale amounts truncate to the currency's decimal places. They do not round.

## Types

- New code has no `any`. Shared types live in the types folder: API DTOs separate from UI types.
- Unclear API shapes use `unknown` plus a guard.
- Legacy `any` stays unless that module is already being edited. Do not drive-by retype the old tree.
- `<script setup lang="ts">`, typed props, strict `===`, and absolute imports.
