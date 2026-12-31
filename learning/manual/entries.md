# Manual Learnings

Entries in this file are decisions and patterns you wrote manually.
- [2026-02-17 04:12:06 UTC] initial flow setup
  - fingerprint: f247dc976ab34432158a70c4b748b1e0dab18b8b3582b8cc01a31a85fac5b95f
  - source: manual
  - status: pending
  - details: Created separate manual and generated learning tracks.
- [2026-10-28 12:48:31 UTC] Feminine colorful UI
  - fingerprint: de1e058310e7f5db532f4759959239cb491f874c6b9b2301d6956a421756c5e9
  - source: manual
  - status: promoted
  - details: Use a feminine theme for UI, color, icons, and visual style because feminine themes win more than other themes. Hue can change per app. A fixed swatch list is not required. The result should still read as feminine. Utility panels stay almost wordless: object plus action, details only on selection.
  - reviewNote: Promoted into skills/ux-product-design
- [2026-10-28 12:48:32 UTC] Product family naming
  - fingerprint: c533fad83f45622c57705b4e73e16f1e9333792d6d48fac0b1def7f32d80715b
  - source: manual
  - status: promoted
  - details: Personal apps share one house name and one mark. Each product is one short word, with bundle id com.<house>.<word>. Color separates them and stays a feminine theme. The job can live in the bundle id. Do not use coded labels as the product name.
  - reviewNote: Promoted into skills/product-family-naming
- [2026-12-31 23:02:25 UTC] Do not echo local secrets
  - fingerprint: 7e6633ea8456297c083fa9abb55e925f8be57641da6769004c07faddb73f726a
  - source: manual
  - status: promoted
  - details: Never repeat tokens, API keys, or .env values from a local file in chat or docs. Why: those values showed up while checking production and must stay private.
  - reviewNote: Promoted into skills/modern-development-practices
