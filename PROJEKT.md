# PROJEKT – Mentalhealthhub

> Vázlat a projektvezető ügynöktől (2026-12-08). A kiadás definícióját JT hagyja jóvá. Ez a repó **csak jóváhagyással** merge-elhető, automatikus merge nincs.

## Mi ez

Böngészőben futó, szerver nélküli webappok gyűjteménye GitHub Pages-en. A repó két, egymástól független alkalmazást tartalmaz:

1. **Mentális Egészség Hub** (`index.html`, és egy bájtra azonos másolata: `mental_health_hub.html`): 12 klinikai szűrőkérdőív magyarul (PHQ-9, GAD-7, EAT-26, OCI-R, PCL-5, PID-5 Brief, MDQ, AUDIT, ISI, LSAS, MSI-BPD, ADHD és autizmus önértékelő). Van benne kiértékelés, komorbiditás-mintázat, dashboard, „Önismeret” és „Klinikus” mód kliens-kezelővel, továbbá nyomtatás/PDF. A repó neve alapján **ez a fő termék**.
2. **Homlok Party** (`homlok/`): színész- és filmkitaláló telefonos partijáték (570 feladvány, billentéses vezérlés, PWA/offline, videós emlék, `node --test` tesztek: 38/38 zöld). Az utolsó 4 commit mind ehhez tartozik, tartalmilag nem kapcsolódik a mentálhigiénés hubhoz.

❓ JT döntése: a Homlok Party maradjon ebben a repóban, vagy költözzön saját repóba (pl. a `tarsasest` mellé)? Melyik a fő termék?

## Kiadás definíciója (vázlat, JT jóváhagyására vár)

### Mentális Egészség Hub
- [ ] Konzolhiba nélkül tölt be mobilon (390px) és asztalon (1920px) a GitHub Pages-címen (`https://jtdevzero.github.io/Mentalhealthhub/`).
- [ ] A fő út végigjárható: beleegyezés → kérdőív kiválasztása → minden oldal kitöltése → eredmény → vissza a hubra, és az eredmény a kártyán megjelenik. Ez legalább a PHQ-9, a GAD-7 és az ADHD/autizmus kérdőívnél teljesül.
- [ ] A localStorage minden olvasása és írása try/catch-ben van. Privát módban, tiltott tárhellyel vagy sérült JSON-nal is betölt az app, legfeljebb mentés nélkül.
- [ ] **Krízis-információ:** a hubon, a beleegyezésnél és minden eredményoldalon kattintható (`tel:`) segélyvonal érhető el, legalább **116-123 (Lelki Elsősegély, ingyenes, éjjel-nappal)** és **112 (segélyhívó)**, az adatok ellenőrzött, aktuális állapotában.
- [ ] Az önsértésre/halálra vonatkozó pozitív válasz (PHQ-9 9. tétel, MSI-BPD 2. tétel) azonnal és az eredményoldalon is feltűnő krízisdobozt mutat.
- [ ] **Adatkezelési tájékoztatás:** a beleegyezés szövege pontosan leírja, mit tárol az app (válaszok, eredmények, Klinikus módban kliensnevek és klinikai jegyzetek), hogy ez az adott böngészőben marad, és hogyan törölhető. Legyen egy „Minden adatom törlése” gomb.
- [ ] A felhasználói szöveg (kliensnév, jegyzet) HTML-escape-elve kerül a felületre, így nem futhat le beillesztett kód.
- [ ] Minden kérdőívnél ott a figyelmeztetés: „szűrés, nem diagnózis”.
- [ ] ❓ JT döntése: kiadjuk-e a Klinikus módot (harmadik fél egészségügyi adata a böngészőben, GDPR-kérdés), vagy az első kiadás csak Önismeret mód legyen?
- [ ] ❓ JT döntése: a kérdőívek magyar fordításainak felhasználási joga tisztázva van-e (pl. a PID-5 és az LSAS szerzői jogvédett)? Kell-e forrásmegjelölés kérdőívenként?

### Homlok Party (ha marad a repóban)
- [ ] A `https://jtdevzero.github.io/Mentalhealthhub/homlok/` címen konzolhiba nélkül tölt be, és fekvő telefonon egy teljes kör végigjátszható gombokkal és billentéssel is.
- [ ] `npm test` zöld.

## Hátralévő lépések

Prioritás szerint. Mindegyik egy PR-nyi feladat.

1. **Kritikus hiba – tárhely-védelem:** a localStorage-olvasás/írás és a `JSON.parse` kerüljön try/catch-be az `index.html`-ben. Ma privát módban vagy sérült adatnál az egész app üres marad. A tárolási formátum nem változik.
2. **Kritikus hiba – XSS:** a kliensnév és a klinikai jegyzet escape-elése `innerHTML` előtt.
3. **Kiadást blokkoló – krízis-információ:** kattintható 116-123 és 112 a hubon, a beleegyezésnél és az eredményoldalon. Krízisdoboz az MSI-BPD önsértés-tételére is.
4. **Kiadást blokkoló – adatkezelési tájékoztatás és „Minden adatom törlése” gomb.** A beleegyezés szövege említse a Klinikus módban tárolt kliensadatokat is.
5. **Fontos hiba – kliens törlése:** ha az aktív kliens előtti klienst törlik, az aktív kliens indexe elcsúszik, és a válaszok rossz klienshez kerülnek.
6. **Fontos hiba – duplikált fő fájl:** az `index.html` és a `mental_health_hub.html` azonos. Az egyik legyen átirányítás, különben a két példány szétválik. ❓ JT döntése: kell-e még a régi `mental_health_hub.html` link?
7. **Csiszolás – akadálymentesség:** a viewportban `maximum-scale=1.0` tiltja a nagyítást. Legyen billentyűzettel kezelhető a hubkártya (most `div onclick`).
8. **Csiszolás – sötét mód:** a `toggleTheme()` és a `hub_dark` kulcs létezik, de nincs hozzá gomb.
9. **Csiszolás – README:** a gyökér `README.md` üres. Írja le a két alkalmazást és a Pages-linkeket.
10. ❓ **Szerkezet:** a Homlok Party kiköltöztetése saját repóba, ha JT így dönt.

## Ismert hibák

Kódátnézésből (2026-12-08), QA még nem volt. A sorszámok az `index.html`-re vonatkoznak, a `mental_health_hub.html`-ben ugyanazok.

- `index.html:679-685`: `localStorage.getItem` és `JSON.parse` try/catch nélkül, a script legfelső szintjén. Tiltott tárhely vagy sérült JSON esetén kivétel keletkezik, és a hub nem renderelődik.
- `index.html:694-699`, `1375`, `1387`: `localStorage.setItem` try/catch nélkül. Megtelt vagy tiltott tárhelynél a mentés kivételt dob.
- `index.html:773` és `index.html:1338`: a kliensnév escape nélkül kerül `innerHTML`-be (stored XSS).
- `index.html:1245`: a klinikai jegyzet escape nélkül kerül a `<textarea>` HTML-be.
- `index.html:1364-1368` (`deleteClient`): az `activeClientIdx` nem igazodik, ha az aktív előtti indexet törlik.
- `index.html:981-987` és `1069`: krízisjelzés csak a PHQ-9 9. tételére van. Az MSI-BPD önsértés-tétele (`index.html:646`) nem vált ki figyelmeztetést.
- 112 sehol nem szerepel. A 116 123 a hubon (`index.html:776`) és a beleegyezésnél (`index.html:213`) nem kattintható link.
- `index.html:210-211`: a beleegyezés csak a saját adatokról szól. A Klinikus mód kliensnevei és jegyzetei (harmadik fél egészségügyi adatai) titkosítatlanul kerülnek a localStorage-ba, erről nincs tájékoztatás, és törlőgomb sincs.
- `index.html:5`: `maximum-scale=1.0` (nagyítás tiltva).
- `index.html:1384`: a `toggleTheme()` sehonnan sincs meghívva.
- `index.html` és `mental_health_hub.html`: teljes duplikátum.
- `README.md`: üres.
- Homlok Party: kódátnézésben nem láttam hibát, a tesztek zöldek. Független QA még nem volt rajta.

## Utolsó QA-ítélet

2026-12-08 – **Élesíthető** (a PROJEKT.md-PR, csak dokumentáció). Az app állapota: az app még nem kiadható: kritikus – tiltott tárhely / sérült JSON esetén üres hub (index.html:679-685), tárolt XSS a kliensnévben (773); fontos – kliens törlésekor elcsúszó index. Részletek: a PR #1 QA-kommentje.

## Mentett adatok formátuma

Ha az alábbi kulcsok neve vagy szerkezete változik, az kizárja az automatikus merge-et. Ebben a repóban amúgy is csak jóváhagyással lehet merge-elni.

### Mentális Egészség Hub (`index.html`, `mental_health_hub.html`)
| Kulcs | Tartalom |
|---|---|
| `hub_mode` | `'self'` vagy `'clinical'` (szöveg) |
| `hub_self_answers` | JSON: `{ [kérdőívId]: { [tételId]: érték } }` (ADHD/autizmusnál kettős válaszok) |
| `hub_results` | JSON: `{ [kérdőívId]: { total, max, label, color, scoreText, subscales, crisis, … } }` |
| `hub_clients` | JSON tömb: `[{ name, created, answers:{…}, results:{…}, notes:{ [kérdőívId]: szöveg } }]`, érzékeny egészségügyi adat |
| `hub_consent` | `'1'`, ha elfogadta a beleegyezést |
| `hub_dark` | `'1'` vagy `'0'` |

### Homlok Party (`homlok/`)
| Kulcs | Tartalom |
|---|---|
| `homlok-settings-v1` | JSON: `{ deck, duration (60/90/120), tilt (bool), sound (bool) }` |
| `homlok-party-v1` | JSON: `{ version: 1, seen: [kártyaId, …] }` |
| `homlok-exclusions-v1` | JSON: `{ version: 1, excluded: [kártyaId, …] }` |

Egyéb: a `homlok/data.js` a pakliadat (JS-modul, nem JSON), a kártya-ID-k a `seen`/`excluded` listák kulcsai. A service worker gyorsítótára `homlok-v4`. JSON-adatfájl nincs a repóban.
