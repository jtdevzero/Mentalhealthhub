# Megállapítások

- A repóban két független app van: a Mentális Egészség Hub (gyökér `index.html`) és a Homlok Party (`homlok/`). Az utolsó commitok mind a Homlokhoz tartoznak. Nyitott kérdés, hogy a Homlok maradjon-e itt.
- Az `index.html` és a `mental_health_hub.html` bájtra azonos. Egy javítást mindkettőben el kell végezni, amíg az egyik nem lesz átirányítás.
- A Hub egyetlen, kb. 1400 soros HTML-fájl inline JS-sel és CSS-sel, build nélkül. Külső függősége csak a Google Fonts.
- A Klinikus mód harmadik fél egészségügyi adatait (név, válasz, jegyzet) tárolja titkosítatlanul a localStorage-ban. Ez adatvédelmi kérdés, JT döntése kell.
- Krízisjelzés csak a PHQ-9 9. tételére van, a 112 hiányzik.
- A Homlok Party kódja rendezett (modulok, tesztek, a localStorage try/catch-ben). `node --test` 38/38 zöld (2026-12-08).
- Lezárt PR nincs a repóban, minden közvetlenül a main ágra került.
- Döntés: a PROJEKT.md csak dokumentáció, kódhoz nem nyúltunk.
