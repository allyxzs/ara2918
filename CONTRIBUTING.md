# Contributing to ARA 2918 — Everyday Guide

Thank you for helping the Everyday Guide make ordinary days run well. Local-first, trilingual (EN/PT/ES) Organization agent: one `index.html`, no build, account or network.

## Ground rules
- **Local-first:** routines, lists and household details stay on the device. No trackers, analytics, remote fonts, CDNs or uploads.
- **i18n parity:** every string in English, Português (PT-BR) and Español with the same meaning; keep the three READMEs in step.
- **Everyday focus:** morning launch, meals and shopping, errands, chore rotation and evening landing. Templates must be reusable and finishable by a tired person.
- **Accessibility:** labels, focus, contrast and touch targets for every household member, including children and older adults.

## Making a change
1. Edit `index.html` or docs directly; nothing to install.
2. Walk the flow in EN, PT and ES.
3. Run:

   ```sh
   node tests/run.mjs
   ```

4. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behaviour changes.
5. Add a `CHANGELOG.md` line under Unreleased.

## Pull requests
- One topic per PR, clear title (for example `Add errand-loop template in PT/ES`).
- Say what a household can now do on an ordinary day that it could not before; note the `node tests/run.mjs` result.
- CI (`.github/workflows/ci.yml`) runs the same command; Pages deploys `main` via `.github/workflows/pages.yml`.

## Português
Mantenha local-first (rotinas no aparelho, sem rastreadores nem rede), paridade i18n EN/PT/ES e o foco do Guia do Dia a Dia: largada da manhã, refeições e compras, recados, rodízio de tarefas e pouso da noite. Abra nos três idiomas e rode `node tests/run.mjs` antes de enviar.

## Español
Mantén local-first (rutinas en el dispositivo, sin rastreadores ni red), paridad i18n EN/PT/ES y el foco de la Guía Cotidiana: arranque de la mañana, comidas y compras, recados, rotación de tareas y aterrizaje nocturno. Abre en los tres idiomas y ejecuta `node tests/run.mjs` antes de enviar.
