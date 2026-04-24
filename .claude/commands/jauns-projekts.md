---
description: Izveido jaunu klienta projektu mapi Projekti/ ar spec/, working/, delivery/ apakšmapēm un nokopē brief.md template
argument-hint: <klienta-slug>
---

# /jauns-projekts <klienta-slug>

Izveido jaunu klienta projekta mapi ar pilnu struktūru un template specifikāciju. **Nesāk** darbu — Marats vispirms aizpilda `brief.md`.

## Argument validation

- Ja `$ARGUMENTS` ir tukšs — apturi un prasi: "Kā nosauksim projektu? (lowercase-ar-defisēm, piem., `acme-lead-sync`)".
- Ja `$ARGUMENTS` satur atstarpes, lielos burtus vai īpašas rakstzīmes — normalizē uz `kebab-case` un pasaki Maratam, kādu slug izmantoji.

## Mapes stāvokļa pārbaude (idempotence + repair mode)

Pirms veidot failus, pārbaudi 5 obligāto failu/apakšmapju esamību:

1. `Projekti/$ARGUMENTS/spec/brief.md`
2. `Projekti/$ARGUMENTS/spec/attachments/.gitkeep`
3. `Projekti/$ARGUMENTS/working/notes.md`
4. `Projekti/$ARGUMENTS/working/drafts/.gitkeep`
5. `Projekti/$ARGUMENTS/delivery/.gitkeep`

**Loģika:**

- **Mape neeksistē vispār** → fresh scaffold, izveido visus 5 failus (skat. nākamo sadaļu).
- **Mape eksistē, visi 5 faili ir** → apturi un paziņo: "Projekts jau pilns. Lietot citu slug vai turpināt ar `sāc projektu Projekti/$ARGUMENTS`?" Nedari neko.
- **Mape eksistē, bet kāds no 5 faili/apakšmapēm trūkst** (daļēji izveidots, piem., pēc crashed run) → **repair mode**:
  - Papildini tikai trūkstošos failus.
  - **Nekad neraksti pāri** esošam `brief.md` vai `notes.md` — tie var saturēt Marata darbu.
  - Paziņo Maratam, kurus konkrētus failus pievienoji un kurus atstāji neaiztiktus.

**Nekad neizdzēs** mapi vai tās failus, pat ja stāvoklis šķiet pretrunīgs. Ja nav skaidrs, kas notiek — apturi un jautā Maratam.

## Izveidojamie faili (ar Write tool)

Izveido šos failus ar minimālo saturu, kas **nav** tukšs (Write neļauj pilnīgi tukšus failus parent direktoriju veidošanai):

### 1. `Projekti/$ARGUMENTS/spec/brief.md`

Nokopē saturu no `Projekti/_templates/spec/brief.md` (vispirms nolasi to ar Read tool, tad uzraksti identisko saturu jaunajā failā). Neaizvieto `<nosaukums>` — Marats aizpildīs pats.

### 2. `Projekti/$ARGUMENTS/working/notes.md`

```markdown
# Darba piezīmes — <$ARGUMENTS>

Audit trail: Q&A, arhitektūras izvēles, execution IDs, iterācijas.

## Izveidots

- Datums: <šodiena YYYY-MM-DD>
- Slug: $ARGUMENTS
```

### 3. `Projekti/$ARGUMENTS/working/drafts/.gitkeep`

Tukšs fails, lai mape eksistē.

### 4. `Projekti/$ARGUMENTS/delivery/.gitkeep`

Tukšs fails, lai mape eksistē. **Nekad** nepiepildi to ar workflow saturu no šīs komandas — tas notiek tikai pēc E2E testa un Marata OK posma 6/6 (skat. `n8n-projekts` skill).

### 5. `Projekti/$ARGUMENTS/spec/attachments/.gitkeep`

Tukšs fails, lai mape būtu gatava screenshotiem/CSV/API docs.

## Pēc izveides — paziņo Maratam

Izvada īsu ziņu (~5 rindas):

```
Izveidots: Projekti/$ARGUMENTS/

Nākamie soļi:
1. Aizpildi Projekti/$ARGUMENTS/spec/brief.md (obligātie lauki)
2. Ielādē pielikumus spec/attachments/ ja vajag
3. Saki: "sāc projektu Projekti/$ARGUMENTS" — aktivizēsies n8n-projekts skill
```

## Ko NE darīt

- **Neaizpildi** `brief.md` ar uzminētu saturu — atstāj tukšu template
- **Nesāc** darbu — šī komanda ir tikai scaffold
- **Neizsauc** `n8n-projekts` skill šeit — tas notiek tad, kad Marats pats paziņo gatavību
- **Nepieskaries** `_templates/` mapei — tikai lasi no tās
