# Scholarsome API Használati Útmutató

Az alkalmazás egy REST API-val rendelkezik (`/api` prefix alatt), amelyen keresztül közvetlenül lehet csatlakozni, tanulószetteket (study set) létrehozni, módosítani, lekérdezni, valamint az import funkciókat használni.

Az API kétféle hitelesítést támogat (`AuthenticatedGuard` és `AuthService.getUserInfo` alapján):
1. **API kulcs (`x-api-key` header)** – kifejezetten külső/programozott hozzáféréshez.
2. **Sütik (`access_token` cookie)** – normál bejelentkezés után.

---

## 1. Hogyan tudsz csatlakozni (Autentikáció)?

### API kulcs generálása és használata

Bár a webes felületen (UI) nincs külön gomb az API kulcsok kezelésére, a backendben a végpontok elérhetők (`AuthController.createApiKey` és `ApiKeyStrategy`).

#### 1. lépés: Bejelentkezés session cookie megszerzéséhez
Jelentkezz be a `POST /api/auth/login` végponton (vagy másold ki a böngészőből az `access_token` sütit):

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "te@email.hu", "password": "jelszo"}' \
  -c cookies.txt
```

#### 2. lépés: API kulcs generálása (`POST /api/auth/apiKey`)
A kapott sütivel hívhatod az API kulcs létrehozó végpontot (`CreateApiKeyDto` alapján a `name` mező maximum 100 karakteres, alfanumerikus karaktereket és szóközt tartalmazhat):

```bash
curl -X POST http://localhost:3000/api/auth/apiKey \
  -H "Content-Type: application/json" \
  -b cookies.txt \
  -d '{"name": "SajatScript"}'
```

Válasz:
```json
{
  "status": "success",
  "data": {
    "name": "SajatScript",
    "apiKey": "generalt-api-kulcs-ertek"
  }
}
```

#### 3. lépés: Kérések küldése `x-api-key` headerrel
Minden további kérésnél elég az `x-api-key` headert elküldeni (nem kell többé süti):

```
-H "x-api-key: generalt-api-kulcs-ertek"
```

#### API kulcs törlése (`DELETE /api/auth/apiKey`)
Ha vissza szeretnéd vonni a kulcsot:
```bash
curl -X DELETE http://localhost:3000/api/auth/apiKey \
  -H "Content-Type: application/json" \
  -H "x-api-key: generalt-api-kulcs-ertek" \
  -d '{"apiKey": "generalt-api-kulcs-ertek"}'
```

---

## 2. Study Set létrehozása API-n keresztül (`POST /api/sets`)

A `POST /api/sets` végponttal (`SetsController.createSet`) közvetlenül JSON formátumban küldheted be a tanulókártyákat.

### Példa kérés:

```bash
curl -X POST http://localhost:3000/api/sets \
  -H "Content-Type: application/json" \
  -H "x-api-key: generalt-api-kulcs-ertek" \
  -d '{
    "title": "Biológia alapok",
    "description": "API-n keresztül létrehozott szett",
    "private": false,
    "cards": [
      {
        "index": 0,
        "term": "Mitokondrium",
        "definition": "A sejt energiaközpontja"
      },
      {
        "index": 1,
        "term": "Riboszóma",
        "definition": "A fehérjeszintézis helye"
      }
    ]
  }'
```

### Mezők (`CreateSetDto` és `CardValidator`):
- `title` *(string, kötelező, max 191 karakter)*: A szett címe.
- `description` *(string, opcionális, max 65535 karakter)*: A szett leírása.
- `private` *(boolean, kötelező)*: Privát legyen-e a szett (`true` / `false`).
- `folders` *(string[], opcionális)*: UUID v4 azonosítók tömbje, ha a szettet rögtön mappákhoz szeretnéd rendelni (pl. `["0cac6b82-897e-4e5e-b51a-3a157e23e9e5"]`).
- `cards` *(tömb, kötelező, legalább 1 elem)*:
  - `index` *(number, kötelező, >= 0)*: A kártya sorrendi indexe a szettben (`0`, `1`, `2`, ...).
  - `term` *(string, kötelező)*: A kártya előlapja / fogalom (HTML-t és base64 kódolt képeket is elfogad).
  - `definition` *(string, kötelező)*: A kártya hátlapja / definíció (HTML-t és base64 kódolt képeket is elfogad).

---

## 3. Import végpontok használata API-n keresztül

Ha meglévő fájlból vagy szövegből szeretnél szettet létrehozni, az import végpontok is meghívhatók API kulccsal (`ConvertingController`):

### A) Quizlet szöveges import (`POST /api/sets/converting/import/quizlet`)
JSON payloaddal működik:
```bash
curl -X POST http://localhost:3000/api/sets/converting/import/quizlet \
  -H "Content-Type: application/json" \
  -H "x-api-key: generalt-api-kulcs-ertek" \
  -d '{
    "title": "Quizlet importált szett",
    "description": "Leírás",
    "private": false,
    "sideDiscriminator": " - ",
    "cardDiscriminator": "\n",
    "set": "Fogalom 1 - Definíció 1\nFogalom 2 - Definíció 2"
  }'
```

### B) CSV fájl import (`POST /api/sets/converting/import/csv`)
`multipart/form-data` formátumban várja a fájlt (max 10 MB):
```bash
curl -X POST http://localhost:3000/api/sets/converting/import/csv \
  -H "x-api-key: generalt-api-kulcs-ertek" \
  -F "file=@/eleresi/ut/kartyak.csv" \
  -F "title=CSV-ből importált szett" \
  -F "description=Leírás" \
  -F "private=false"
```

### C) Anki `.apkg` csomag import (`POST /api/sets/converting/import/apkg`)
`multipart/form-data` formátumban várja az `.apkg` fájlt (max 30 MB):
```bash
curl -X POST http://localhost:3000/api/sets/converting/import/apkg \
  -H "x-api-key: generalt-api-kulcs-ertek" \
  -F "file=@/eleresi/ut/pakli.apkg" \
  -F "title=Ankiból importált szett" \
  -F "description=Leírás" \
  -F "private=false"
```

---

## 4. További hasznos végpontok

- **Saját szettek lekérése:** `GET /api/sets/user/me`
- **Adott felhasználó szettjeinek lekérése:** `GET /api/sets/user/:userId`
- **Adott szett lekérése:** `GET /api/sets/:setId`
- **Szett módosítása:** `PATCH /api/sets/:setId`
- **Szett törlése:** `DELETE /api/sets/:setId`
- **Mappák kezelése:** `GET /api/folders/user/me`, `POST /api/folders`, `PATCH /api/folders/:folderId`, `DELETE /api/folders/:folderId`
