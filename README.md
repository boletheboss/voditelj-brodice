# ⚓ Voditelj Brodice — Interaktivna skripta

Interaktivna web-skripta za polaganje ispita za **voditelja brodice**, izrađena prema
priručniku **Ive Slavice** *„Voditelj brodice – skipper"*. Cilj je aktivno učenje:
pregledno gradivo + dijagrami + igre + kvizovi + simulacija ispita.

- **Tehnologija:** jedan samostalan `index.html` (HTML + CSS + JavaScript), **bez vanjskih
  ovisnosti i bez backenda**. Radi i lokalnim otvaranjem datoteke.
- **Izgled:** tamna „pomorska" tema, responzivno (mobitel/desktop), sidebar navigacija.
- **Napredak:** sprema se lokalno u pregledniku (`localStorage`) — bez prijave i servera.
- **Deploy:** Vercel (push na `main` pokreće novi deploy).
- **Izvor gradiva:** poveznica na PDF knjigu ugrađena u naslovnu (hero) sekciju.

---

## 📚 Gradivo (6 poglavlja + dodaci)

### 1. Meteorologija
- **Vjetrovi na Jadranu** — 10 vjetrova (bura, burin, levanat, jugo široko/oštro, lebić,
  pulenat, maestral, tramuntana, nevera) s opisom, smjerom, jačinom i razinom opasnosti.
- **Beaufortova skala (0–12)** — brzina u čvorovima, m/s i km/h + naziv i tlak (kg/m²).
- **Petersonova skala (0–9)** — stanje mora i visina vala (odvojena tablica).
- **Bilješke** — barometar/tlak, magla, predznaci vremena, anticiklonska/ciklonska bura.
- **Interaktivna ruža vjetrova** — hover za naziv + mini-kviz na klik.

### 2. Navigacija
- Osnovni pojmovi: koordinate (φ, λ), mjerne jedinice (Nm, kabel, čvor), Merkatorova karta.
- Znakovi na pomorskim kartama — 5 kategorija (**obličje obale / vrsta dna / skraćenice / opasnosti na karti / ostale oznake**), trojezično (nj./hr./eng.).
- **Lateralne oznake** (sustav „A" — crveno lijevo, zeleno desno) s dijagramom.
- **Kardinalne oznake** (N/E/S/W kvadranti: boje, čunjevi, svjetla).
- **Oznake opasnosti**: usamljena, posebne, nove opasnosti (s animacijom svjetla).
- **Svjetionici i svjetla** — čitanje oznaka + **animacije** vrsta svjetala (F, Oc, Fl, Q, Iso, Al).
- **Deriva** (zanošenje vjetra), **utjecaj morske struje**, **određivanje pozicije** (2 azimuta, pramčani kut).
- Kompas, kurs/azimut, **varijacija i devijacija**.
- 🧮 **Kalkulator kurseva** (Kk ↔ Kp uz Var i Dev).
- 🧮 **Tablica devijacije** — interaktivni upit (Kk → Dev) + izračun s tablicom.

### 3. Pravila plovidbe (COLREGS)
- Pravila izbjegavanja sudara: suprotni kursevi, presijecanje, pretjecanje, jedrenjaci, tjesnaci.
- **Zvučni signali** (manevar + smanjena vidljivost).
- **Svjetla i signalna tijela** + **tablica vidljivosti** svjetala po veličini plovila.
- **Signali opasnosti**.
- Svjetla po tipu plovila: mehanički pogon, jedra/vesla, ribarice (koča), N.U.C., P.O.M.M.,
  minolovac, bagerovanje, ograničeno gazom, pilotaža (P.U.S.P.), usidreno, nasukano.
- 🎮 **Igra: prepoznaj svjetla plovila** (8 scenarija).

### 4. Motoristika
- Princip rada motora (2-taktni i 4-taktni, benzinski i Diesel).
- Kontrola motora u pogonu + **intervali održavanja** (dnevno / 100 / 300 / 600 h).
- Ekologija Jadranskog mora.

### 5. Mornarski radovi i vještine
- **Sidrenje** — tablica (težina sidra/konop po duljini) + pravila (konop 3× dubina mora).
- **Uzlovi** — korak-po-korak prikaz (stepper).
- Oprema plovila (< 12 m) — obalna i otvorena plovidba.
- **Čovjek u moru** (mehanički pogon i jedra).
- Manovra — pristajanje i odlazak.
- **Prva pomoć utopljeniku**.

### 6. Radiotelefonija
- Osnove (VHF/UKW, kanali, frekvencije, simplex/duplex).
- Vrste poziva: **MAYDAY / PAN PAN / SECURITE** s primjerima procedure.
- **Međunarodni signalni kodeks** + 🎮 **igra povezivanja zastavica** (memory).
- **Tablica sricanja** (fonetska abeceda) i brojevi.
- Hrvatske obalne VHF radio postaje.

### Dodatci
- Savjeti voditeljima plovila (sigurnost, sudari, spašavanje).
- **Pomorski pojmovnik** (tumač termina).

---

## 🎮 Interaktivne značajke

| Značajka | Opis |
|----------|------|
| **Sidebar + pretraga** | Navigacija po poglavljima i pretraga sadržaja. |
| **Progress bar** | Traka napretka čitanja pri skrolanju. |
| **Kvizovi** | **191 pitanje** (met. 18 · nav. 33 · pravila 38 · mornarski 24 · radio 16 · motoristika 16 · **natuknice Sunny Way 46**). Nasumičan redoslijed pitanja i odgovora, objašnjenja, **„Ponovi netočne"**. |
| **★ Ispitne natuknice (Sunny Way)** | Poseban kviz s 46 pitanja složenih točno prema natuknicama koje dijeli škola; teme koje se najčešće traže na ispitu. Ulaze i u simulaciju ispita. |
| **Simulacija ispita** | Vidi ispod. |
| **Igra: svjetla plovila** | 8 scenarija — prepoznaj tip plovila po svjetlima. |
| **Igra: signalne zastavice** | Memory-igra (8 parova slovo ↔ značenje). |
| **Igra: ruža vjetrova** | Hover + mini-kviz smjerova. |
| **Kalkulator kurseva** | Kk ↔ Kp uz varijaciju i devijaciju. |
| **Tablica devijacije** | Interaktivni upit i izračun. |
| **Animacije svjetala** | Vizualne animacije ritmova svjetionika i svjetala. |
| **Pamćenje napretka** | `localStorage`: rezultati kvizova, ✓ kvačice u izborniku, „Nastavi gdje si stao", reset. |

### 📝 Simulacija ispita
Probni ispit u formatu pravog ispita:
- Izbor broja pitanja: **10 / 20 / sve (191)**, nasumično iz svih poglavlja.
- **Tajmer** s odbrojavanjem (1 min po pitanju), jedno pitanje odjednom, kretanje naprijed/nazad.
- Točni odgovori **skriveni tijekom ispita** (prikazuju se tek na kraju).
- Rezultat: **Položio / Pao** uz prag **80%**, **razrada po područjima**, **pregled svih grešaka**
  (tvoj odgovor vs. točan + objašnjenje), **„Ponovi netočne"**.
- Zadnji rezultat se pamti i prikazuje na startu.

---

## 🗂 Struktura projekta

```
voditelj-brodice-app/
├── index.html              # cijela aplikacija (HTML + CSS + JS)
├── README.md               # ovaj dokument
├── ANALIZA-POBOLJSANJA.md  # detaljna analiza vs. priručnik + prijedlozi
├── .gitignore              # ignorira .vercel
└── .vercel/                # Vercel deploy (nije u gitu)
```

## ▶️ Pokretanje lokalno
- **Najjednostavnije:** dvoklik na `index.html`.
- **Preko servera** (preporučeno, radi sve značajke): u folderu pokreni
  `python3 -m http.server 8000` pa otvori `http://localhost:8000`.

---

## ✅ Nedavne izmjene
- **Fond pitanja proširen na 191** — dodan poseban odjeljak/kviz **★ Ispitne natuknice (Sunny Way)** s 46 pitanja prema natuknicama škole: oznake dubina i vrste dna na karti, sidrenje (3–5× dubina), ronilačke bove, ekvator/Greenwich, smjerovi vjetrova, pravila prednosti, dnevni/noćni znakovi (usidren, N.U.C.), dokumenti i udaljenosti (osiguranje >15 kW, 150 m od plaže, 50 m od brane, 100 m za kupače), tipovi motora te radio (195/VHF 16, dual watch, simplex/duplex, MAYDAY/PAN PAN/SECURITE, fonetska abeceda). Pitanja ulaze i u simulaciju ispita.
- Dodana sekcija **„Zadaci s kartom"** (praktični dio) + navigacijski računski zadaci (brzina/vrijeme/udaljenost).
- Ispravljena **Beaufortova tablica** (stupac brzine bio je zamijenjen tlakom kg/m²);
  Beaufort i Peterson razdvojeni.
- Dodano **pamćenje napretka** (localStorage) + „Nastavi gdje si stao".
- Kvizovi: **nasumičan redoslijed** pitanja/odgovora + **„Ponovi netočne"**.
- Dodana **Simulacija ispita**.
- Dopunjeni **Znakovi na pomorskim kartama** — 5 kategorija (dodane „Opasnosti na karti" i „Ostale oznake" + nedostajući redovi), sve prema priručniku.
- **Fond pitanja proširen s 27 na 120** (svjetla, znakovi, oprema, motoristika, VHF, propisi…), utemeljen na priručniku i ispitnom programu. Simulacija ispita ih automatski koristi.

---

## 🚀 Što dalje (prijedlozi)

Poredano po utjecaju na učenje. Detaljna razrada je u [`ANALIZA-POBOLJSANJA.md`](./ANALIZA-POBOLJSANJA.md).

| Prioritet | Zahvat | Zašto | Trud |
|-----------|--------|-------|------|
| **1** | **Flashcards** (kartice „okreni + znam/ne znam") | Najbolje za gradivo napamet: vjetrovi, svjetla, zastavice, fonetska abeceda, VHF kanali. Ponavlja netočne. | srednji |
| **2** | **Proširiti igru zastavica** na svih 26 slova + brojeve, sa **stvarnim izgledom zastavica** | Sada pokriva samo 8 slova bez slika. | srednji |
| **3** | **Proširiti igru svjetala** | Dodati tegljenje (teglač + tegljeno), bagerovanje, nasukano kao zaseban scenarij; „obrnuti" mod (sastavi svjetla). | srednji |
| **4** | **Offline / PWA** (manifest + service worker) | Da radi bez interneta na moru/telefonu. | srednji |
| **5** | **Ispis / cheat-sheet** | Jedna stranica za štrebanje (Beaufort, svjetla, signali) prilagođena ispisu. | mali |
| **6** | **Svijetla tema** + **tipkovnica za kvizove** (1–4, Enter) | Čitljivost na suncu i brže rješavanje. | mali |
| **7** | **Još pitanja + slike** | Dodati pitanja sa slikama svjetala/oznaka i proširiti fond prema službenom ispitnom katalogu. | srednji |

✅ **Gotovo:** fond pitanja proširen na 191 · zadaci s kartom (praktični dio) · dopunjeni znakovi na kartama (5 kategorija) · simulacija ispita · pamćenje napretka · ispravak Beaufort tablice.

### Manje sadržajne dorade
- Provjeriti oznaku svjetla `Git` (vjerojatno OCR-typo za `Glt` — *Gleichtaktfeuer / Izo*).

---

*Skripta je pomoćni alat za učenje. Za službene uvjete i propise vrijedi važeći Pravilnik o
brodicama i jahtama te gradivo ispitne komisije.*
