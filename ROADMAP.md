# ROADMAP — BiPolarMonitor

Appka na sledování nálady (Flutter + FastAPI + OpenFace/ML na SPARKu, API na NASu) a statické stránky na GitHub Pages.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: udržované (aplikace funkční, fáze 1–4 hotové)
- Poslední commit 2026-11-22
- Sdílené balíčky: žádné; chybí Ol1n Pass, telemetrie, žádost o hodnocení

## Zbývá

- [ ] Certificate pinning: v `certificate_pinning.dart` je pořád placeholder SHA-256 (`zdroj: Prompts/03-PLAN-phase-3.md`, kód ověřen)
- [ ] Firebase konfigurace (`google-services.json`, `GoogleService-Info.plist`) se necommituje; push je bez ní nefunkční (neověřeno, zda je v CI secretech) (`zdroj: firebase/SETUP.md`)
- [ ] OpenFace: AU analýza je sidecar `backend/openface`, ale `negative_affect` vyžaduje trénink na AVEC datasetu (IRB/licence) (`zdroj: Prompts/03, 04`)
- [ ] Pasivní monitoring (akcelerometr, screen time; HealthKit/Google Fit) (`zdroj: Prompts/04-PLAN-phase-4.md`)
- [ ] Psychiatrický/admin pohled (emotional_avoidance, raw AU) (`zdroj: Prompts/03, 04`)
- [ ] Accessibility (font scaling, contrast) a shared-element přechody — v kódu nenalezeno (neověřeno) (`zdroj: Prompts/02-PLAN-phase-2.md`)
- [ ] Víc osob v záběru (varování), enrollment z videa, PDF česky (`zdroj: Prompts/04-PLAN-phase-4.md`)

## Poznámky

- Pozn.: checkboxy v Prompts/01–02 jsou zastaralé: export JSON, DELETE /user/data, `local_database.g.dart`, haptika a pinning jsou v kódu.

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
