# Transcript Refinery → Scholarsome Integrációs Lehetőségek

Ez a dokumentum összefoglalja, hogyan lehet a `transcript-refinery` által generált kártya- és kérdés-felelet jegyzeteket (`_flashcards.md`, `_qa.md`, `_bloom.md`) áttölteni a Scholarsome alkalmazásba.

---

## 1. Kiindulási állapot (Forrás és Cél formátumok)

### Forrás: `transcript-refinery` jegyzetek
A `transcript-refinery` háromféle kártya-jellegű Markdown jegyzetet állít elő YAML frontmatterrel (`title`, `channel`, `source_url`, `language`, `generated_at`, `visibility`, `translation_of`), amelyekhez a kártyabontó parser már megvan a `src/deploy/cards.ts` és `src/recipe/cards.ts` fájlokban:

1. **`flashcards` (`_flashcards.md` / `_flashcards.hu.md`)**:
   - `## Kérdés` fejléc
   - Alatta lévő bekezdés(ek): a válasz
2. **`qa` (`_qa.md` / `_qa.hu.md`)**:
   - `**Kérdés?**` (félkövér első sor, kérdőjellel a végén)
   - Alatta lévő bekezdés(ek): a válasz
3. **`bloom` (`_bloom.md` / `_bloom.hu.md`)**:
   - `## Kérdés` fejléc
   - Alatta a válasz bekezdés
   - `**Why:** ...` magyarázat
   - `*Level · Difficulty*` címkesor (pl. `*Remember · Beginner*`)

### Cél: `scholarsome` REST API
- **Autentikáció**: `x-api-key` header (`AuthenticatedGuard`).
- **Szett létrehozása / frissítése**: `POST /api/sets` és `PATCH /api/sets/:setId`
  - Payload (`CreateSetDto`): `title`, `description`, `private` (boolean), `folders` (UUID tömb), `cards` (`[{ index, term, definition }]`).
  - A `term` és `definition` mezők HTML formázást is elfogadnak (`<b>`, `<i>`, `<br>`, `<p>`).
- **Mappák kezelése**: `GET /api/folders/user/me`, `POST /api/folders` (`title`, `description`).

---

## 2. Lehetséges megvalósítási módok

### A) Közvetlen API-szinkron a `transcript-refinery`-ből (`POST /api/sets`) — ⭐ Ajánlott
A `transcript-refinery` jelenlegi `refinery deploy` (`src/deploy/deploy.ts`) parancsának mintájára épített exporter/sync modul.

- **Működés:**
  1. Beolvassa a vaultból a `_flashcards.md`, `_qa.md` (és opcionálisan `_bloom.md`) fájlokat és a frontmatterüket.
  2. A meglévő parser logikával (`cards.ts`) kinyeri a `{ question, answer }` párokat, és az egyszerű Markdown jelöléseket (pl. `**Why:**`, `*Remember · Beginner*`, sortörések) Scholarsome-kompatibilis HTML-lé (`<b>`, `<i>`, `<br>`) alakítja.
  3. Lekérdezi vagy létrehozza a mappát (`POST /api/folders`) például a `channel` (csatorna) vagy nyelv alapján.
  4. Meghívja a `POST /api/sets` végpontot az `x-api-key` headerrel.
- **Előnyök:**
  - **Idempotens frissítés (`PATCH /api/sets/:setId`):** Ha a jegyzet újragenerálódik (`generated_at` változik), nem duplikálja a szettet, hanem frissíti a meglévőt.
  - **Mappák (`folders`) automatikus kezelése:** A csatornák vagy témák automatikusan mappákba rendeződnek.
  - **Láthatóság (`visibility`) leképezése:** A frontmatter `visibility: private` / `public` értéke közvetlenül átadható a Scholarsome `private: true / false` mezőjének.
  - Nincs szükség köztes fájlokra (CSV / Quizlet txt).

---

### B) Önálló CLI szinkronizáló script (`scripts/sync-refinery.ts`)
Ha a `transcript-refinery` core parancsait nem szeretnénk bővíteni, egy önálló TypeScript/Node.js script is elvégezheti a feltöltést.

- **Működés:**
  - Argumentumként megkapja a vault útvonalát (vagy egy konkrét `.md` fájlt), a Scholarsome URL-t és a `SCHOLARSOME_API_KEY`-t.
  - Feldolgozza a Markdown fájlokat, és a `POST /api/sets` végponton keresztül feltölti őket.
- **Előnyök:**
  - Gyorsan elkészíthető, mindkét repó core kódjától függetlenül futtatható.

---

### C) Natív Markdown (`.md`) import végpont és UI a Scholarsome-ban
A Scholarsome `ConvertingController` (`apps/api/src/app/converting/converting.controller.ts`) bővítése a meglévő Quizlet, CSV és Anki `.apkg` importok mellett egy 4. lehetőséggel: **`POST /api/sets/converting/import/markdown`**.

- **Működés:**
  - A Scholarsome webes felületén (Import menü) közvetlenül feltölthető egy `_flashcards.md`, `_qa.md` vagy `_bloom.md` fájl.
  - A backend kiolvassa a YAML frontmatterből a címet/leírást, a törzsből pedig a `## Kérdés` vagy `**Kérdés?**` blokkokat kártyákká alakítja.
- **Előnyök:**
  - Kényelmes, ha a böngészőben, kézzel szeretnénk egy-egy fájlt behúzni CLI használata nélkül.

---

### D) Meglévő CSV import végpont használata (`POST /api/sets/converting/import/csv`)
A Scholarsome már rendelkezik CSV importtal (`ConvertingService.csvToCards`), amely 2 oszlopos (`"term","definition"`) CSV fájlt vár.

- **Hátrányok a `POST /api/sets`-hez képest:**
  - Mindenképp kell hozzá egy konvertáló script, ami a `.md`-ből CSV-t gyárt — ugyanennyi erőfeszítéssel közvetlenül a `POST /api/sets` JSON végpont is hívható.
  - A CSV import végpont (`ImportSetFromFileDto`) nem támogatja a `folders` megadását létrehozáskor.
  - *(Megjegyzés: A Quizlet szöveges importot érdemes kerülni, mert a `quizletStringToCards` egyszerű karakteres `.split()`-et használ, így ha a kártya szövegében előfordul a határoló karakter, elcsúszik a feldolgozás.)*

---

## 3. Összehasonlító táblázat

| Megoldás | Automatizáltság | Mappák (`folders`) & Update | HTML formázás | Mikor érdemes választani? |
| :--- | :---: | :---: | :---: | :--- |
| **A) `POST /api/sets` integráció a Refinery-be** | Teljes (CLI / auto) | ✅ Igen | ✅ Igen | Ha a `refinery deploy`-hoz hasonlóan egy paranccsal akarod szinkronizálni a vaultot. |
| **B) Önálló CLI script (`sync-refinery.ts`)** | Magas (CLI) | ✅ Igen | ✅ Igen | Ha gyorsan, a Refinery kódjának érintése nélkül akarsz feltölteni fájlokat. |
| **C) Natív `.md` import a Scholarsome UI-ban** | Kézi (Drag & Drop) | ❌ Csak utólag | ✅ Igen | Ha a webes felületen akarsz egyenként `.md` fájlokat feltölteni. |
| **D) Meglévő CSV import** | Közepes | ❌ Nem | Korlátozott | Csak ha külső CSV-alapú eszközzel kell összekötni. |

---

## 4. Tisztázandó tervezési kérdések a megvalósítás előtt

Amikor elkezdjük a megvalósítást (pl. `/grill-with-docs` segítségével), az alábbi kérdéseket érdemes eldönteni:
1. **Szettek szemcsézettsége:** Egy videó `_flashcards.md`, `_qa.md` és `_bloom.md` jegyzetei külön-külön Study Setként jöjjenek létre (pl. `[Flashcards] Cím`, `[Q&A] Cím`), vagy egyesítve?
2. **Kétnyelvűség (EN / HU):** Csak a magyar (`_flashcards.hu.md`), csak az eredeti, vagy mindkettő külön szettként kerüljön fel?
3. **Mappaszerkezet (`folders`):** A Scholarsome mappák a `channel` (csatorna), a dokumentumtípus (`flashcards`/`qa`/`bloom`), vagy a nyelv (`hu`/`en`) szerint csoportosítsanak?
4. **Frissítés és azonosítás:** Hogyan kövessük nyomon, melyik refinery jegyzethez melyik Scholarsome `setId` tartozik (pl. frontmatter mezőben, lokális state fájlban, vagy a szett `description` mezőjében elhelyezett meta-azonosítóval)?
