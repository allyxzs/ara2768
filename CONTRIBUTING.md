# Contributing to ARA 2768 · Fauna Guide · Owls

Thank you for helping this local-first, trilingual (EN/PT/ES) owl Fauna Guide grow. Contributions of every size are welcome: a corrected fact, a clearer species description, a translation fix, or a new guiding scenario.

## Ground rules
- **Local-first, always.** The agent must keep working from a single `index.html` with no account, no tracking and no network calls. Guide logs stay in the browser (`localStorage`, `ara2768:` prefix) unless the user exports them.
- **Trilingual parity.** Every user-facing string exists in English, Portuguese (pt-BR) and Spanish. If you change a fact, quiz question, species card or label in one language, update the other two in the same change. The READMEs and `docs/guide.md` follow the same rule.
- **Beginner-friendly and inclusive.** Explanations should work for first-time listeners and for visitors who experience owls mainly by ear. Avoid jargon or explain it.
- **Owl ethics.** Never lead groups to exact nest sites, avoid playback near nests, and keep torches off roosting birds.

## Development workflow
1. Fork and clone the repository, or edit directly if you have access.
2. Open `index.html` in a browser and try your change in all three languages.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   The tests check required files, EN/PT/ES parity, and the six facts, quiz questions and species entries. CI runs the same command on every push and pull request.
4. Keep commits small and descriptive, one logical change per commit.

## What to work on
- New guiding scenarios in `examples/scenarios.md` (English, with PT and ES summaries).
- Clearer guiding advice in `docs/guide.md`, keeping the three language sections equivalent.
- Accessibility: keyboard navigation, contrast, and screen-reader labels in all three languages.
- Bug fixes in `index.html` that preserve the local-first design.

## Pull requests
Describe what changed, which languages you touched, cite your source for any new fact, and confirm that `node tests/run.mjs` passes.

## Português (resumo)
Contribuições são bem-vindas mantendo: local-first (sem conta, sem rede, dados no navegador), paridade trilíngue EN/PT/ES, linguagem acolhedora e inclusiva para iniciantes e ética com as corujas. Antes de enviar, rode `node tests/run.mjs`.

## Español (resumen)
Las contribuciones son bienvenidas manteniendo: local-first (sin cuenta, sin red, datos en el navegador), paridad trilingüe EN/PT/ES, lenguaje acogedor e inclusivo para principiantes y ética con los búhos. Antes de enviar, ejecuta `node tests/run.mjs`.
