# Analiza aplikacije "Voditelj Brodice" i prijedlozi za bolje učenje

> Usporedba interaktivne skripte (`index.html`) s izvornim priručnikom Ive Slavice
> (skenirani PDF, 34 lista / 67 stranica knjige). Datum: 07.07.2026.

---

## Sažetak (TL;DR)

Aplikacija je **vrlo dobra** i iznenađujuće **vjerna priručniku**. Pokriva svih 6 ispitnih
područja, ima interaktivne dijagrame, animacije svjetala, kalkulator kurseva, tablicu
devijacije, tri igre i 27 kviz-pitanja. Provjerio sam ključne "opasne" dijelove — **tablica
devijacije, formule kurseva i svjetla plovila su 100% točni** naspram izvora.

Za "da bi se bolje naučilo" tri su glavna smjera:

1. **Ispraviti par sadržajnih grešaka** (najvažnija: Beaufort tablica — stupac `m/s` zapravo
   sadrži *pritisak vjetra u kg/m²* iz knjige, a ne brzinu).
2. **Popuniti manje rupe u gradivu** (npr. igra zastavica pokriva 8 od 26 slova).
3. **Dodati mehanizme aktivnog učenja** — pamćenje napretka, simulacija ispita, veći i
   nasumični fond pitanja, flashcards za štrebanje napamet. **Ovo je najveći dobitak za učenje.**

---

## 1. Što aplikacija već radi jako dobro

- ✅ **Pokrivenost** — svih 6 poglavlja + dodaci (signalni kodeks, sricanje, prva pomoć,
  savjeti, pojmovnik, VHF postaje) prate sadržaj knjige.
- ✅ **Točnost jezgre** — tablica devijacije (svih 36 vrijednosti), formule
  `Kk = Kp − Var − Dev` / `Kp = Kk + Var + Dev`, i konfiguracije svjetala plovila slažu se s
  priručnikom.
- ✅ **Interaktivnost** — animirana svjetla svjetionika, igra prepoznavanja svjetala plovila,
  ruža vjetrova s tooltipom, memory-igra zastavica, kalkulator + iterativni izračun s devijacijom.
- ✅ **UX** — sidebar, pretraga, progress-bar, "natrag na vrh", responsivno za mobitel.

Ovo je čvrsta baza — prijedlozi ispod su nadogradnja, ne popravak.

---

## 2. Sadržajne (činjenične) ispravke

### 2.1 ⚠ Beaufort tablica — stupac "m/s" je zapravo *pritisak vjetra (kg/m²)*
**Prioritet: visok** — ovo se uči napamet, a krivi je broj.

U aplikaciji (sekcija *Skala vjetrova*) stupac `m/s` ima vrijednosti:
`0,2 · 0,8 · 2 · 4 · 7 · 7 · 11 · 17 · 25 · 34 · 47 · 63`.

To su **točno vrijednosti iz stupca "Pritisak vjetra kg/m²"** u knjizi (str. 11), a **ne brzina
vjetra**. Posljedično su i stupci `čv` i `km/h` posloženi nepouzdano (npr. Bo 4 i Bo 5 dijele
iste vrijednosti; Bo 11 pokazuje "63 m/s" što je nerealno).

**Ispravno (standardna Beaufortova skala):**

| Bo | čvorovi | m/s | km/h | Naziv |
|----|---------|------|--------|-------|
| 0 | <1 | 0–0,2 | <1 | Tišina |
| 1 | 1–3 | 0,3–1,5 | 1–5 | Lahor |
| 2 | 4–6 | 1,6–3,3 | 6–11 | Povjetarac |
| 3 | 7–10 | 3,4–5,4 | 12–19 | Slab vjetar |
| 4 | 11–16 | 5,5–7,9 | 20–28 | Umjereni vjetar |
| 5 | 17–21 | 8,0–10,7 | 29–38 | Svjež vjetar |
| 6 | 22–27 | 10,8–13,8 | 39–49 | Umjereno jak vjetar |
| 7 | 28–33 | 13,9–17,1 | 50–61 | Jak vjetar |
| 8 | 34–40 | 17,2–20,7 | 62–74 | Vrlo jak vjetar |
| 9 | 41–47 | 20,8–24,4 | 75–88 | Olujan vjetar |
| 10 | 48–55 | 24,5–28,4 | 89–102 | Jaka oluja |
| 11 | 56–63 | 28,5–32,6 | 103–117 | Žestoka oluja |
| 12 | ≥64 | ≥32,7 | ≥118 | Orkan |

> Preporuka: prikazati raspone (ne jednu vrijednost) i po želji zadržati stupac "pritisak
> (kg/m²)" iz knjige kao zaseban, točno označen stupac.

### 2.2 Beaufort ↔ Peterson spojeni "1:1"
U knjizi su to **dvije neovisne skale** (jačina vjetra 0–12 i stanje mora 0–9), namjerno
razdvojene. Aplikacija ih stavlja u isti red kao da su poravnate, pa se pri vrhu pojave prazne
ćelije i pomak. Nije "krivo", ali može zbuniti. Prijedlog: dvije odvojene tablice, ili jasna
napomena da poravnanje nije 1:1.

### 2.3 Sitno
- Provjeriti tipografiju kod oznaka svjetala (npr. `Git`/`Glt` — u knjizi *Gleichtaktfeuer*
  → hrvatski *Izo*); trenutno stoji `Git` (vjerojatno OCR/typo za `Glt`).

---

## 3. Pokrivenost gradiva (male rupe)

Gradivo je uglavnom kompletno. Ono što bih dopunio radi ispita:

- **Igra signalnih zastavica** pokriva samo **8 od 26 slova** i bez slika zastavica. Knjiga
  ima cijelu abecedu + brojeve + ponavljače + "kodeks-inteligenca". → proširiti na svih 26 +
  prikazati stvarne zastavice (SVG).
- **Igra svjetala** ima 8 scenarija — nedostaju npr. **tegljenje (teglač + tegljeno)**,
  **bagerovanje (crvena/zelena strana prolaza)** i **nasukano plovilo** kao zaseban scenarij.
- **Sricanje (fonetska abeceda)** postoji kao tablica, ali nema **vježbe** (npr. "kako se
  sriče tvoj poziv?" drill). Isto vrijedi za **pojmovnik** (idealno za flashcards).
- **Motoristika**: intervali održavanja (dnevno / 100 / 300 / 600 h) i razlike 2-taktni/4-taktni
  postoje u tekstu — dobar kandidat za kviz-pitanja kojih trenutno gotovo nema u tom poglavlju.

---

## 4. Poboljšanja za učenje ("da bi se bolje naučilo") — najveći dobitak

Aplikacija je odlična **referenca**; sada je pretvorimo u **alat za aktivno učenje i uvježbavanje ispita**.

### 4.1 Pamćenje napretka (`localStorage`) — *brza pobjeda*
Trenutno se ništa ne pamti između sesija (0 korištenja `localStorage`). Dodati:
- spremanje riješenih kvizova i rezultata,
- "nastavi gdje si stao",
- oznaka pročitanih poglavlja u sidebaru (✓).

### 4.2 Simulacija ispita — *najveći utjecaj*
Stvarni ispit je **miješan i vremenski ograničen**. Dodati "Probni ispit":
- nasumično izvuče N pitanja iz svih poglavlja,
- tajmer + prag prolaza (npr. 80%),
- na kraju: rezultat po područjima + popis grešaka za ponavljanje.

### 4.3 Veći i nasumični fond pitanja + "ponovi greške"
- Trenutno 27 pitanja, fiksni redoslijed i fiksne opcije. → **promiješati redoslijed pitanja i
  ponuđenih odgovora** pri svakom pokretanju (kod za `shuffleArray` već postoji u igrama).
- Povećati fond (cilj ~15–20 po poglavlju), s naglaskom na "napamet" gradivo (vjetrovi, svjetla,
  zvučni signali, zastavice, VHF kanali).
- Gumb **"Ponovi netočne"** — vježba samo ono što je promašeno.

### 4.4 Flashcards / spaced repetition za štrebanje
Idealno za: nazive vjetrova↔smjer↔jačina, karakteristike svjetala, značenja zastavica,
fonetsku abecedu, pojmovnik, VHF kanale. Jednostavan "okreni karticu + znam/ne znam"
mehanizam s ponavljanjem netočnih dovoljno je za veliki napredak.

### 4.5 Proširiti postojeće igre
- **Svjetla plovila**: dodati "obrnuti" mod — *ti sastavi svjetla* za zadani tip plovila.
- **Zastavice**: svih 26 + brojevi, sa stvarnim izgledom zastavice.
- **Ruža vjetrova**: mod "pogodi smjer za zadani vjetar" (trenutno je obrnuto).

### 4.6 Povratna informacija o slabim područjima
Nakon kvizova/ispita prikazati "tvoja slaba područja: Pravila plovidbe (55%), Radio (60%)" i
link ravno na to poglavlje.

---

## 5. UX / tehnička poboljšanja (opcionalno)

- **Offline / PWA** — da radi bez interneta na moru/telefonu (dodati manifest + service worker).
- **Ispis / PDF cheat-sheet** — jedna stranica za štrebanje (Beaufort, svjetla, signali).
- **Svijetla tema** — trenutno samo tamna; svijetla pomaže čitljivosti na suncu.
- **Tastatura** za kvizove (1–4 za odgovore, Enter za sljedeće).

---

## 6. Prijedlog prioriteta

| # | Zahvat | Utjecaj na učenje | Trud |
|---|--------|-------------------|------|
| 1 | Ispraviti Beaufort tablicu (2.1) | visok (točnost) | mali |
| 2 | Pamćenje napretka `localStorage` (4.1) | srednji | mali |
| 3 | Promiješati pitanja/odgovore + "ponovi greške" (4.3) | visok | mali |
| 4 | Simulacija ispita (4.2) | vrlo visok | srednji |
| 5 | Flashcards za "napamet" gradivo (4.4) | visok | srednji |
| 6 | Proširiti fond pitanja (4.3) | visok | srednji (sadržaj) |
| 7 | Proširiti igre zastavica/svjetala (4.5) | srednji | srednji |
| 8 | PWA / offline + ispis (5) | srednji | srednji |

**Preporučeni prvi korak:** #1 + #2 + #3 zajedno (sve su "male" izmjene u istom `index.html`,
a odmah daju točniji sadržaj + osjećaj napretka + korisniji kviz).

---

*Napomena: analiza je rađena usporedbom sa skeniranim priručnikom; brojčane ispravke (Beaufort)
temelje se na standardnoj Beaufortovoj skali jer je izvorni stupac u knjizi bio pritisak vjetra.*
