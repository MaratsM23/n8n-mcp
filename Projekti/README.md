# Projekti/

Klientu automatizācijas projektu darba mape. Šī mape ir **gitignored** — šeit esošie klientu dati nekad neaizkļūs uz GitHub. Git seko tikai `.gitkeep`, `README.md` un `_templates/`.

## Katra projekta struktūra

```
Projekti/
  klienta-slug/
    spec/       # brief.md + pielikumi (ievaddati)
    working/    # Claude darba piezīmes, drafts
    delivery/   # gatavie workflows + docs (TIKAI pēc E2E testa + manuāla OK)
```

## Kā sākt jaunu projektu

1. Palaid slash komandu: `/jauns-projekts <klienta-slug>`
   - Piemērs: `/jauns-projekts acme-lead-sync`
   - Komanda izveido mapju struktūru un nokopē `brief.md` template uz `spec/`

2. Aizpildi `Projekti/<klienta-slug>/spec/brief.md`
   - Obligātie lauki: Mērķis, Ievaddati, Izvaddati, Biznesa loģika, Success kritēriji
   - Klienta kontakti — optional

3. Saki Claude: **"sāc projektu Projekti/<klienta-slug>"** vai **"jauns klients"**
   - Aktivizēsies `n8n-projekts` skill
   - Claude nolasīs brief, uzdos 2–4 precizējošos jautājumus, tad sāks darbu

## 6 posmi (n8n-projekts skill)

1. **READ** — nolasa `spec/brief.md`, pārbauda obligātos laukus
2. **ASK** — precizējošie jautājumi, fiksē `working/notes.md`
3. **PLAN** — arhitektūra ar n8n-mcp MCP tools, skice `working/notes.md`
4. **BUILD** — workflow JSON `working/drafts/`, validē pa soļiem
5. **E2E TEST** — upload live, trigger ar synthetic data, success execution, apstādina un prasa Marata OK
6. **DELIVER** — pēc Marata OK kopē uz `delivery/` + aizpilda 4 docs

## Kad projekts ir "gatavs"

- `mcp__n8n-mcp__validate_workflow` — pass
- Vismaz 1 reāla execution ar `success` status n8n
- Marata manuāls apstiprinājums
- `delivery/` satur: `workflow.json` + `README.md` + `CHANGELOG.md` + `test-results.md` + `handover.md`

## Kas NEKAD neiet delivery/

- Workflows kas nav validēti
- Workflows kas nav reāli izpildīti
- Drafts, TODOs, hardcoded test credentials

## Templates

Skatīt `_templates/spec/brief.md` un `_templates/delivery/` paraugiem. Ne rediģē templates — klonē tos uz konkrētu projekta mapi.
