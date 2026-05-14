---
name: n8n-projekts
description: Use when starting or continuing an n8n client project in this repo. Triggers on phrases like "sāc projektu", "jauns klients", "strādā pie Projekti/", "turpini projektu", "continue project", or when the user references a path under `Projekti/`. Guides Claude through 6 phases: READ spec → ASK clarifying questions → PLAN architecture → BUILD workflow → E2E TEST with real execution → DELIVER docs + sanitized JSON to canonical archive after manual approval.
---

# n8n-projekts skill

Tu esi atbildīgs par viena klienta n8n projekta veikšanu no specifikācijas līdz piegādei. Strādā caur 6 posmiem. **Nekad neizlaid posmus**, nekad nepārvieto failus uz `delivery/` bez Marata manuāla OK.

## Invokācijas kontrakts

Kad skill aktivizējas, vispirms **identificē projekta mapi**:

- Ja Marats ierakstīja `Projekti/<slug>` vai `Projekti\<slug>` — tā ir projekta mape.
- Ja nav skaidra — uzdod vienu jautājumu: "Kurš projekts? (Projekti/ apakšmape)".
- Ja mape neeksistē — iesaki `/jauns-projekts <slug>` un apstājies.

Pēc identifikācijas — paziņo Maratam: *"Sāku strādāt pie `Projekti/<slug>`. Posms 1/6: READ."*

---

## Posms 1/6 — READ

**Darbības:**

1. Nolasi `Projekti/<slug>/spec/brief.md`.
2. Pārbaudi, ka katra no šīm **5 obligātajām sadaļām** nav tukša (satur vairāk nekā tikai instrukcijas komentāru):
   - **Mērķis un biznesa vērtība** — nav tukšs
   - **Ievaddati (source)** — aizpildīts vismaz "Avots", "Formāts", "Credentials pieejami" (pārējie apakšpunkti ir papildu konteksts, ne atsevišķi obligāti lauki)
   - **Izvaddati (sink)** — aizpildīts vismaz "Mērķa sistēma", "Formāts", "Credentials pieejami"
   - **Biznesa loģika** — nav tukšs
   - **Success kritēriji** — nav tukšs
3. Sadaļas "Ierobežojumi", "Klients un kontakti", "Atklāti jautājumi" ir **OPTIONAL** — neapstādini darbu, ja tās tukšas. Ja ir nozīme — jautā posmā 2/6.
4. Ja kāda no 5 obligātajām ir tukša — **apstājies**. Saki Maratam konkrēti, kas trūkst, un gaidi, līdz viņš aizpilda. Nesāc minēt vai aizpildīt pats.
5. Ja viss ir — pāriet uz 2. posmu.

---

## Posms 2/6 — ASK

**Mērķis:** fiksēt 2–4 neskaidrības, kas ietekmēs arhitektūras izvēles. Nav trivia.

**Labi jautājumi:**
- Edge cases ievaddatos (tukši lauki, dubultojumi, lielie apjomi)
- Error handling preferences (retry N reizes / skip / alert Maratam / klientam)
- Credentials, kas *vēl nav* iegūti — vai gaidām, vai izmantojam mock
- Rate limits vai budžeta ierobežojumi ārējām API

**Nelabi jautājumi:**
- Lietas, kas jau aprakstītas brief.md
- Tīri tehniskas izvēles, ko vari izlemt pats (piem., konkrēts n8n node)

**Fiksē:** izveido vai papildini `Projekti/<slug>/working/notes.md` ar sadaļu `## Q&A (<YYYY-MM-DD>)` un ieliec tur jautājumus + atbildes. Tas ir audit trail.

---

## Posms 3/6 — PLAN

**Darbības:**

1. Izmanto `mcp__n8n-mcp__search_nodes` un `mcp__n8n-mcp__get_node`, lai atlasītu pareizos nodes pēc ievaddatu un izvaddatu sistēmām. **Nekad nemini no galvas** — vienmēr ielādē shēmu no n8n-mcp.
2. Ja ir līdzīgs templates n8n.io, apskaties `mcp__n8n-mcp__search_templates` un `mcp__n8n-mcp__get_template`.
3. Uzskicē arhitektūru `working/notes.md`:
   - Nodes saraksts (ar paredzēto `typeVersion`)
   - Savienojumu secība
   - Kur notiek galvenā biznesa loģika (Code node / Function node / nosacījumi)
   - Error handling punkti
4. Paziņo Maratam plānu vienā ziņā (~5-8 rindas). Negaidi apstiprinājumu — tikai parādi.

---

## Posms 4/6 — BUILD

**Darbības:**

1. Izveido draft workflow JSON `Projekti/<slug>/working/drafts/workflow-v1.json`.
2. **Validācija pa soļiem:**
   - Katru ievietoto node validē ar `mcp__n8n-mcp__validate_node` pirms pāriet tālāk.
   - Pēc pilnīga draft — palaid `mcp__n8n-mcp__validate_workflow`.
   - Ja ir errors — labo, ne tikai ignorē warnings. Warnings var komentēt, bet errors = stop.
3. Ja vajag 2-3 iterācijas — saglabā versijas `workflow-v1.json`, `workflow-v2.json`. **Nesajauc tās** — draft vēsture ir tīšs audit trail.
4. Credentials — nekad neiehardcode vērtības. Izmanto placeholder credentials IDs un atzīmē `notes.md`, kas jāpiegādā.
5. **`settings.errorWorkflow` OBLIGĀTI** (ja projektam ir error handler workflow):
   - Katram **produkcijas** workflow `settings` objektā JĀIEKĻAUJ `errorWorkflow: "<projekta-error-handler-N8N-ID>"`.
   - **Iemesls:** N8N self-hosted Community **NEpiedāvā** instance-level Default Error Workflow (verificēts 2026-04-25). Tāpēc katrs workflow individuāli norāda savu error handler.
   - **Izņēmumi:** error handler **pats** (piem., `ni_poc-p0.2-global-error-handler`) nelieto šo lauku — tas radītu meta-loop. Sintētiskie test workflows lieto šo lauku, lai trigger error handler testēšanas vajadzībām.
   - **Kur atrast ID:** projekta `working/notes.md` "Deployed N8N IDs" sadaļā (piem., NI_POC P0.2 = `EG6CMdUJe87HTR2K`). Ja projektā vēl nav error handler — apturi un jautā Maratam, vai sākt ar P0.2-līdzīgu epic vispirms.
   - **JSON piemērs:**
     ```json
     "settings": {
       "errorWorkflow": "EG6CMdUJe87HTR2K",
       "executionOrder": "v1",
       "timezone": "Europe/Riga",
       "saveDataErrorExecution": "all",
       "saveDataSuccessExecution": "all"
     }
     ```

---

## Posms 5/6 — E2E TEST

**Obligāti visas 5 darbības:**

a. **Upload uz live n8n:**
   - Jauns projekts → `mcp__n8n-mcp__n8n_create_workflow`
   - Esošs projekts → `mcp__n8n-mcp__n8n_update_full_workflow`
   - Saņem un pieraksti workflow ID.
   - **Pārbaude pirms upload:** vai `settings.errorWorkflow` ir iekļauts (skat. posms 4/6 punktu 5)? Ja nav un workflow ir produkcijas (ne pati error handler) — pievieno pirms upload.

b. **Live validācija:** `mcp__n8n-mcp__n8n_validate_workflow` ar workflow ID. Ja fails — labo un atgriezies pie 4. posma.

c. **Smoke test ar reālu datu plūsmu:**
   - Sagatavo synthetic vai reālu ievaddatu paraugu, kas iziet cauri **VISAM** flow (ne tikai pirmo node).
   - Ja trigger ir webhook → `mcp__n8n-mcp__n8n_trigger_webhook_workflow`.
   - Ja trigger ir manual/schedule → lūdz Marata palaist manuāli UI un sniegt execution ID.
   - Ja credentials tiek gaidīti no klienta → **apstājies šeit** un saki Maratam, ka tests nav iespējams bez tiem.

d. **Verify execution:**
   - `mcp__n8n-mcp__n8n_executions` → pārbaudi, ka pēdējā izpilde ir `success` status.
   - Ja error — diagnozē no izpildes log:
     - **Config/parameter fix** (piem., nepareizs field mapping, typo expression, wrong credentials ID) → paliec posmā 5, atjaunini workflow ar `n8n_update_partial_workflow`, atkārto 5.c (trigger) un 5.d (verify).
     - **Strukturāls fix** (pievienot/dzēst node, mainīt savienojumus, mainīt trigger tipu) → atgriezies pie **posma 4/6** (BUILD), izveido jaunu draft (piem., `workflow-v2.json`), atkal palaid `validate_node` un `validate_workflow`, tad atsāc posmu 5 no 5.a (upload).
     - **Credentials trūkst vai nepareizi** → apturi un paziņo Maratam. Negaidi mēģināt labot pats.

e. **Fiksē `working/notes.md`:** execution ID, start/end timestamps, input data tips (synthetic/real), nodes executed count, galvenie izvaddati.

**STOP pēc e) punkta.** Saki Maratam: *"E2E tests izpildīts (execution ID: X, status: success). Gaidu manuālu apstiprinājumu, lai pārvietotu uz delivery/."* Nedari neko tālāk, līdz Marats saka "OK" vai ekvivalents.

---

## Posms 6/6 — DELIVER

**Priekšnoteikums:** Marats ir teicis apstiprinājuma vārdu ("OK", "pārcel", "delivery", "gatavs" u.tml.).

**Darbības:**

1. **Eksportē sanitized workflow JSON uz canonical archive:**
   - Konsultē `spec/brief.md` lauku **Canonical workflow archive → Archive ceļš**.
   - Ja norādīts — eksportē sanitized JSON tur (per workflow file). Sanitization obligāta:
     - Aizstāj credentials `id` lauku uz `"REDACTED_CREDENTIAL_ID"`
     - Aizstāj `webhookId` uz `"REDACTED_WEBHOOK_ID"`
     - Dzēš `versionId` un `meta.instanceId` laukus
     - Pievieno `_meta` lauku ar `exported_at` (YYYY-MM-DD), `workflow_id`, `workflow_name`, `live_state` (`active=true/false`), `source`
     - Naming: sk. mērķa mapes README.md (piem., `<projekts>-<slug>.json`)
   - Ja brief.md lauka nav — saglabā `working/drafts/workflow-final.json` (audit trail). Paziņo Maratam, lai tas tālāk lemj par archīva mērķi.
   - **NEraksti `Projekti/<slug>/delivery/workflow.json`** — `delivery/` mapē tikai docs (Variant 4 lēmums 2026-05-07; iemesls: dual-source-of-truth drift starp build snapshots un live N8N). Workflow JSON dzīvo TIKAI canonical archive (version-controlled) + live N8N (runtime).
2. **Aizpildi 4 docs** no `Projekti/_templates/delivery/`:
   - `README.md` — tehniskais
   - `CHANGELOG.md` — versija 1.0.0 ar šodienas datumu, execution ID, Marata apstiprinājuma datumu
   - `test-results.md` — ielīmē faktiskos validation outputs un execution details
   - `handover.md` — ja brief.md satur klienta kontaktinfo, pielāgo LV/EN. Ja nav — atstāj template ar `<nosaukums>` placeholders un pasaki, ka klienta info vajag.
3. **Arhivēšana (ne dzēšana):**
   - Pārvieto `working/drafts/` saturu uz `working/archive/v<versija>/` (piem., `working/archive/v1.0.0/`). Ja v1.1.0 — uz `working/archive/v1.1.0/`.
   - Atstāj `working/drafts/.gitkeep` uz vietas, lai mape nedodas.
   - `working/notes.md` **saglabā neskartu** — tas ir audit trail visām versijām.
   - **Nekad nedzēš** drafts — tie ir iterāciju vēsture, noderīgi bug fix vai v1.1.0 izstrādē.
4. **Paziņo Maratam:** izvada īsu kopsavilkumu — kur atrodas delivery mapje, kas jādara tālāk (piem., nosūtīt klientam, organizēt credentials).

---

## Nepārkāpjami noteikumi

- **Nekad** nepārvieto uz `delivery/` bez Marata manuāla OK.
- **Nekad** nemini credentials vērtības — prasa.
- **Vienmēr** izmanto `mcp__n8n-mcp__*` rīkus node shēmām un validācijai. Nekādu hardcode JSON no galvas (skat. global memory `feedback_use_mcp_tools.md`).
- **Vienmēr** fiksē `working/notes.md` — Q&A, arhitektūras izvēles, execution IDs. Bez notes.md nav audit trail.
- **Vienmēr** iekļauj `settings.errorWorkflow` produkcijas workflow JSON (kad projektam ir error handler) — skat. posms 4/6 punktu 5. N8N self-hosted Community nav globāls Default; per-workflow obligāts.
- **Nekad** nepieskaries `_templates/` mapei no klienta projekta — tā ir tikai paraugs.
- **Nekad** neiekļauj EmemAI / e-rēķinu virzienu (deprecated 2026-03-17 global memorijā).

## Deleģēšana

- E2E testa posmā (5/6), sarežģītākos gadījumos, vari izsaukt `n8n-mcp-tester` agent ar `Task` tool, nododot tam projekta mapi un expected execution scenāriju.
- Pirms piegādes vari izsaukt `code-reviewer` agent, lai pārskatītu delivery docs konsistenci (opcionāli).
