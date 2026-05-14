# Projekta brief: <nosaukums>

> **Instrukcija:** Aizpildi visus obligātos laukus (`[ ] OBLIGĀTI`). Claude nesāks darbu, ja kāds no tiem būs tukšs. Optional laukus aizpildi tikai ja tiem ir nozīme šim projektam.

---

## [ ] OBLIGĀTI: Mērķis un biznesa vērtība

<!--
- Ko šis workflow automatizē?
- Kāds manuāls process tiek aizvietots?
- Cik laika/kļūdu tas ietaupa mēnesī?
- Kāpēc tagad — kas mainījās, ka tas kļuva par prioritāti?
-->



---

## [ ] OBLIGĀTI: Ievaddati (source)

<!-- No kurienes dati nāk? Gmail, Google Sheets, webhook, REST API, DB, CSV upload, Airtable, forma? Obligāti aizpildi vismaz "Avots", "Formāts" un "Credentials pieejami". Pārējie apakšpunkti ir noderīgi, bet neapstādinās darba sākšanu. -->

- **Avots:**
- **Formāts:** (JSON / CSV / e-pasta teksts / HTML / attēls / cits)
- **Biežums:** (real-time / katras 5 min / stundas / dienas / on-demand)
- **Apjoms:** (cik ierakstu/dienā, peak/average)
- **Credentials pieejami:** (Jā / Nē / Daļēji — kas trūkst)
- **Sample dati (synthetic OK):**

```
<ielīmē 1-2 paraugus kā dati izskatās reālībā>
```

---

## [ ] OBLIGĀTI: Izvaddati (sink)

<!-- Kur dati iet? DB, e-pasts, Slack, Teams, ERP, CRM, Google Sheet, webhook? Obligāti aizpildi vismaz "Mērķa sistēma", "Formāts" un "Credentials pieejami". -->

- **Mērķa sistēma:**
- **Formāts:**
- **Triggers:** (kas notiek tur kad dati ierodas)
- **Credentials pieejami:** (Jā / Nē / Daļēji)
- **Unikalitāte / duplicātu apstrāde:**

---

## [ ] OBLIGĀTI: Biznesa loģika

<!--
- Kādas transformācijas, filtri, if/else, mapping?
- Kādi lauki obligāti; kā pildīt tukšos?
- Kas notiek kļūdu gadījumā (retry, skip, alert)?
- Vai ir jāsaglabā audit log?
-->



---

## [ ] OBLIGĀTI: Success kritēriji

<!--
- Kad šis workflow ir "gatavs"?
- Kā izmērīt (piem., "0 manuāli ieraksti dienā", "< 5 min reakcijas laiks")?
- Ko pirmo pārbaudīs klients pēc piegādes?
-->



---

## Ierobežojumi (OPTIONAL)

<!-- Laiks, budžets, tehniskie ierobežojumi (self-hosted n8n / cloud), compliance (GDPR, klientu dati), valodas, time zones. Aizpildi tikai ja ir nozīme — Claude jautās posmā 2/6 ja vajag. -->



---

## Klients un kontakti (OPTIONAL)

<!-- Aizpildi tikai ja vajag personalizētu handover.md klienta valodā -->

- **Uzņēmums:**
- **Kontaktpersona:**
- **Valoda (LV/EN/RU):**
- **Tehniskais līmenis:** (iesācējs / vidējs / advanced — ietekmē handover.md detalizāciju)

---

## Canonical workflow archive (OPTIONAL)

<!--
Kur tiek glabāts sanitized workflow JSON archive (version-controlled)?
Ja norādīts — posms 6/6 eksportēs sanitized JSON uz šo mapi (REDACTED credentials/webhookIds, _meta lauks).
Ja nav — workflow JSON paliks tikai `working/drafts/workflow-final.json` audit trail. Marats tālāk pats lems par archīvu.

NB: `Projekti/<slug>/delivery/` mapē JSON faili VAIRS NETIEK rakstīti — tur tikai docs (Variant 4 lēmums 2026-05-07).
-->

- **Archive ceļš:** (piem., `C:\Users\Marats\Desktop\NI_POC\platform\n8n-templates\exports\`)
- **Naming pattern:** (sk. mērķa mapes README.md, piem., `<projekts>-<slug>.json`)

---

## Atklāti jautājumi un pieņēmumi

<!-- Šeit Marats var ierakstīt lietas, kas nav skaidras. Claude ASK posmā tās piesauks. -->


