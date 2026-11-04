# Fork és Branching Stratégia (`pcsontos/scholarsome`)

Ez a dokumentum rögzíti a `pcsontos/scholarsome` fork (`origin`) és az eredeti `A-Dalton/scholarsome` (`upstream`) közötti branching és Pull Request munkafolyamatot.

---

## 1. A 3 típusú branch és a szerepük

```
upstream/develop (A-Dalton/scholarsome)
       │
       ▼ (git pull --ff-only)
    develop  ──────────────► pr/<nev> (PR az A-Dalton:develop felé)
       │                        │
       ▼ (git merge develop)    ▼ (opcionális azonnali merge)
   pcsontos  ◄──────────────────┘
       │
       ▼
  feat/<nev> (saját funkciók, agent worktree-k)
```

### 1. `develop` — Érinthetetlen tükörkép (Mirror)
- **Szabály:** Erre a branch-re **soha nem commitolunk közvetlenül**.
- **Szerepe:** 1:1-ben tükrözi az `upstream/develop` (`A-Dalton/scholarsome`) állapotát.
- **Előnye:** Bármikor egyetlen paranccsal (`git pull --ff-only upstream develop`) konfliktusmentesen frissíthető, és mindig garantáltan tiszta kiindulópontot ad az upstream PR-okhoz.

### 2. `pcsontos` — Saját fő (trunk) branch
- **Szabály:** Ez a saját fejlesztések, konfigurációk és a saját példány (deploy) alapértelmezett fő ága.
- **Mit tartalmaz?**
  - Az agent skillek konfigurációját (`CLAUDE.md`, `AGENTS.md`, `docs/agents/`, `GLOSSARY.md`, `docs/adr/`).
  - A saját dokumentációkat (`docs/`).
  - A saját integrációkat és funkciókat (pl. `transcript-refinery` szinkronizáció).
- **Napi munka:** Mindig ezen a branchen állunk, vagy ebből nyitunk saját `feat/...` branch-eket és `git worktree`-ket (így minden worktree-ben automatikusan ott vannak az agent konfigurációk).

### 3. `pr/<nev>` — Felajánlások az eredeti repónak (`upstream`)
- **Szabály:** Ha olyan hibajavítást vagy funkciót készítünk, amit vissza szeretnénk küldeni az eredeti `A-Dalton/scholarsome` repóba, azt mindig a tiszta `develop` branch-ről indított `pr/<nev>` ágon tesszük.
- **Miért nem a `develop`-ra commitolunk?** Ha az eredeti szerző nem fogadja el a PR-t, változtatást kér, vagy squash-merge-öl, a `develop` águnk elcsúszna az `upstream/develop`-tól. Külön `pr/<nev>` branch-csel a `develop` mindig tiszta marad.

---

## 2. Gyakorlati receptek

### A) Saját funkció fejlesztése (csak a saját forkunkba)
```bash
# 1. Győződj meg róla, hogy a pcsontos ágon vagy
git checkout pcsontos

# 2. (Opcionális) Nyiss feature branch-et vagy használj worktree-t
git checkout -b feat/refinery-sync

# 3. Fejlesztés és commit után olvaszd vissza a pcsontos ágba
git checkout pcsontos
git merge feat/refinery-sync
git push origin pcsontos
```

### B) Upstream PR készítése (ha már előre tudod, hogy közösbe megy)
```bash
# 1. Frissítsd a tiszta develop ágat az upstream-ből
git checkout develop
git pull --ff-only upstream develop
git push origin develop

# 2. Nyiss új PR branch-et a tiszta develop-ról
git checkout -b pr/fix-login-bug develop

# 3. Készítsd el a javítást, commitold és pushold a saját forkodra
git add .
git commit -m "fix: resolve login cookie issue"
git push -u origin pr/fix-login-bug
```
- Ezután a GitHubon a `pcsontos:pr/fix-login-bug` ágból nyithatsz Pull Requestet az `A-Dalton:develop` ágra. (Ebben nem lesznek benne a `CLAUDE.md` és `docs/` fájlok.)
- **Ha azonnal használni akarod a saját `pcsontos` ágadban is (mielőtt upstream-en elfogadnák):**
  ```bash
  git checkout pcsontos
  git merge pr/fix-login-bug
  git push origin pcsontos
  ```

### C) Upstream PR készítése utólag (`cherry-pick` a `pcsontos` ágról)
Ha a `pcsontos` ágon (agent skillekkel / worktree-ben) fejlesztettél valamit, és utólag döntesz úgy, hogy beküldöd az eredeti repóba:
```bash
# 1. Nézd meg a releváns kód-commit hash-ét a pcsontos ágon
git log --oneline -n 5

# 2. Válts a tiszta develop-ra, frissítsd, és nyiss belőle pr/ ágat
git checkout develop
git pull --ff-only upstream develop
git checkout -b pr/uj-funkcio develop

# 3. Emeld át CSAK a tiszta kód-commit(oka)t
git cherry-pick <commit-hash>

# 4. Pushold és nyisd meg a PR-t A-Dalton:develop felé
git push -u origin pr/uj-funkcio
```
*(Tipp: a `pcsontos` ágon érdemes az agent/docs módosításokat külön commitban tartani az alkalmazáskód-módosításoktól, hogy a `cherry-pick` mindig tiszta legyen.)*

### D) Újdonságok behúzása az eredeti repóból (`upstream` → `develop` → `pcsontos`)
Amikor az `A-Dalton/scholarsome` repóban új változások jelennek meg:
```bash
# 1. Frissítsd a tükör develop branch-et
git checkout develop
git pull --ff-only upstream develop
git push origin develop

# 2. Olvaszd be a változásokat a saját fő ágadba (pcsontos)
git checkout pcsontos
git merge develop
git push origin pcsontos
```
