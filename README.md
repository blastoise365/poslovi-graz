# Poslovi — Graz

Četiri statičke čekliste. **Ništa se ne čuva na serveru** — kvačice žive samo u
`localStorage` pretraživača onoga ko gleda stranicu, i svaka lista ima svoj ključ.

| Lista | Putanja | Za koga |
|---|---|---|
| Sanacija šteta (voda/požar/buđ) | `/` | rođak sa Belfor iskustvom |
| Osiguranje — Lehre i ulazni poslovi | `/versicherung/` | rođak koji tek završava školu |
| PKA — Lehre u apoteci | `/pka/` | isti rođak, druga struka |
| Buchhaltung, kancelarija, sekretarijat | `/buchhaltung/` | prijatelj rođaka (odrasla osoba, nemački ~B2) |

Zajednički `stil.css` i `app.js`, svaka lista ima svoj `podaci.js`.

## Oznake na listi sanacija (14.10.2026)
Na sanaciji umesto kućice svaka kartica ima tri dugmeta: **Prijavio se**, **Odbijen** i
**Ne odgovara** (ovo poslednje pita za razlog, nije obavezan). `app.js` ih uključuje samo na
stranici koja ima dugme `#kopiraj` (sanacija i buchhaltung) — osiguranje i PKA i dalje imaju kućicu.

Oznake su i dalje samo u `localStorage`. Dugme **Kopiraj spisak** (tab „Završeno“) daje tekst
tipa `Odbijen: DRYSTAR Österreich` — pri sledećem osvežavanju liste taj spisak se upiše u
`podaci.js` kao `status`/`razlog`, pa važi na svakom uređaju, a te firme se ne traže ponovo.

## PKA lista (31.08.2026)
Drugačiji izvor od ostale dve: okosnica je **WKO Lehrbetriebsübersicht**, zvanični registar
firmi koje smeju da obučavaju učenike. Za Štajersku i zanimanje PKA upisano je 139 apoteka —
46 u Grazu, 13 u okolini, i sve su na listi. Taj registar daje samo naziv i adresu, pa su
telefoni i mejlovi dokupljeni sa sajtova samih apoteka; gde ih nema, kartica ih nema.

Otvorenih **PKA Lehrstelle u Grazu: 0** (u celoj Štajerskoj 1, Stainach). Zato je lista
rangirana obrnuto od očekivanog: na vrhu su apoteke koje traže *gotovu* PKA i ne mogu da je
nađu, jer je to apoteka koja će razmisliti o učeniku. Napomene i taj plan stoje u
`<section class="napomene">` na vrhu `pka/index.html`, ne u `podaci.js`.

Stranica koristi i par novih klasa u zajedničkom `stil.css` (`.napomene`, `.sanse`,
`.sansa`, `.kljucno`) — ostale dve liste ih ne koriste.

## Provera podataka (27.08.2026)
Svi linkovi otvoreni, svi mejl domeni imaju MX zapis, kontakti upoređeni sa zvaničnim
sajtovima firmi — rezultat stoji u polju `provereno` na svakoj kartici.

**Linkovi ka `jobs.ams.at`:** običan download vraća praznu JavaScript ljusku, ali headless
Chrome (`--dump-dom`, `--virtual-time-budget=20000`) prikaže ceo oglas — tako su AMS oglasi
provereni 07.12.2026. Link se otvori i kad oglas više ne postoji; nestao oglas prikazuje
„Fehlerseite – Nicht gefunden“.

## Lokalno
    ./pokreni.sh          # http://127.0.0.1:8765

## Dodavanje firme
Otvori odgovarajući `podaci.js`, kopiraj jedan `{ ... }` blok, izmeni polja.

- `link: null` → nema oglasa, prikazuje "javiti se direktno"
- `vecKontaktirano: true` → startuje u tabu "Završeno" (rođak je ne vidi u "Aktivno")
- `status: "prijavio" | "odbijen" | "neodgovara"` (+ `razlog: "..."`) → isto, ali sa oznakom
  (sanacija i buchhaltung)
- `preporuka: 1..5` → redosled sortiranja
- `lehre: true` → LEHRE oznaka (osiguranje i buchhaltung)
- `nivo: "bez iskustva" | "traži iskustvo" | "traži ispit"` → oznaka nivoa (samo buchhaltung)
- `nemacki: "..."` → koliko nemačkog oglas traži; `⚠` na početku = traže više od B2 (samo buchhaltung)
- `kontaktNas: { ime, uloga, email, telefon }` → oznaka "govori naš jezik?" (pretpostavka po imenu)
- `kontaktAlt: "..."` → rezervni kontakt ili zvanična adresa firme
- `provereno: "..."` → šta je 27.08.2026 upoređeno sa sajtom firme; prikazuje se
  zelenim okvirom ispod napomene. Izostavi polje ako stavka nije proveravana.

Posle izmene: `git add -A && git commit -m "..." && git push` — GitHub Pages
se osveži za minut-dva.

## Napomena o commit-ovima
Repo ima **lokalni** `user.email` (`...@users.noreply.github.com`) i `core.sshCommand`
sa privatnim ključem, da se firmini podaci ne mešaju. Globalni git config nije diran.
