---
name: layered-app-architecture
description: >-
  Layer a personal TypeScript app into types, lib, application, and a thin
  shell. Use when adding an Electron or Next app, or when the user asks for
  that layered structure. Pair with product-family-naming for the name and mark.
---

# Layered app architecture

Presentation goes through an application layer. Domain types stay free of I/O.

| Layer | Where | May import |
| --- | --- | --- |
| Domain | `types/` | nothing from app, components, or lib |
| Infrastructure | `lib/<concern>/` with a barrel | node and I/O inside that concern |
| Application | `application/` | `types`, `lib` |
| Presentation | `app/`, `components/`, or a menu-bar renderer | `application`, `types`, and only the client-safe `lib` barrel |
| Shell | `app/api` or `electron/` | infrastructure directly, kept thin |

- The client barrel (`lib/index.ts`) exports constants, formatters, and the logger. It does not export filesystem, database, or process listeners. A renderer that imports the barrel must still typecheck without Node globals.
- Log through `lib/logger`. Do not call `console` in app code.
- Tests live in `tests/unit` and run against the compiled output.
- A menu-bar utility stays an Electron panel. Do not wrap it in Next.js. A larger workspace may use Next.js, with API routes calling `lib` and the page calling the application hook only.
