# BanketLux — Statički veb-sajt

Moderan, responzivan statički veb-sajt za iznajmljivanje šatora i opreme za proslave **BanketLux** (Užice i Zlatiborski okrug), izrađen čistim HTML5, CSS3 i vanilla JavaScript-om bez eksternih frameworka.

## Struktura fajlova

```text
BanketLux/
├── index.html
├── README.md
├── css/
│   └── styles.css
├── js/
│   └── app.js
└── assets/
    └── img/
        ├── favicon.svg
        ├── hero-proslava.jpg
        ├── satra-6x12.jpg
        ├── satra-8x5.jpg
        ├── paviljon.jpg
        ├── okrugli-stolovi-mala-satra.jpg
        ├── okrugli-stolovi-velika-satra.jpg
        ├── barski-stolovi.jpg
        ├── stolice.jpg
        ├── hladnjaca.jpg
        ├── rashladna-vitrina-mala.svg
        ├── rashladna-vitrina-velika.svg
        ├── galerija-01-satra-6x12.jpg
        ├── galerija-02-paviljoni-barski-stolovi.jpg
        ├── galerija-03-postavka-unutar-satre.jpg
        ├── galerija-04-okrugli-sto-stolice.jpg
        ├── galerija-05-vecernji-paviljon.jpg
        └── galerija-06-mobilna-hladnjaca.jpg
```

## 1. Kako da zamenite ili dodate fotografije

Vaših 6 postojećih fotografija iz foldera već je kopirano u `assets/img/` pod jasnim imenima. Originalne `IMG-20261217-WA000*.jpg` fajlove u korenu foldera možete slobodno obrisati pre objave jer ih sajt ne koristi direktno.

- **Zamena postojećih fotografija:** samo prepišite željeni fajl u `assets/img/` istim imenom (npr. `satra-6x12.jpg`, `stolice.jpg`, `okrugli-stolovi-velika-satra.jpg`). Preporučena širina je `1200–1600 px` (JPG ili WebP, ispod `400 KB` radi brzog učitavanja).
- **Fotografije za rashladne vitrine:** trenutno su postavljene vektorske grafike (`rashladna-vitrina-mala.svg` i `rashladna-vitrina-velika.svg`). Kada budete imali prave fotografije, ubacite ih kao `assets/img/rashladna-vitrina-mala.jpg` i `assets/img/rashladna-vitrina-velika.jpg`, pa u `index.html` promenite ekstenziju `.svg` u `.jpg`.
- **Instagram link:** u fajlu `index.html` potražite komentar `ZAMENITE LINK` (dva mesta — u sekciji Kontakt i u Footeru) i zamenite `https://www.instagram.com/banketlux/` tačnom adresom vašeg Instagram profila.

## 2. Kako da objavite sajt na GitHub Pages (besplatno)

1. Napravite nalog na [github.com](https://github.com) (ako ga već nemate) i kliknite **New repository**.
2. Unesite naziv repozitorijuma (npr. `banketlux`), izaberite **Public** i kliknite **Create repository**.
3. Kliknite **uploading an existing file** i prevucite fajlove `index.html`, `README.md`, foldere `css/`, `js/` i `assets/` (nemojte kačiti stare `IMG-20261217-WA000*.jpg` fajlove iz korena). Kliknite **Commit changes**.
4. U repozitorijumu otvorite **Settings → Pages**.
5. Pod **Build and deployment → Source** izaberite **Deploy from a branch**, zatim granu **main** i folder **`/ (root)`**, pa kliknite **Save**.
6. Posle 1–2 minuta sajt će biti javno dostupan na adresi:
   `https://<vase-korisnicko-ime>.github.io/banketlux/`
7. *(Opciono)* Ako kupite domen (npr. `banketlux.rs`), upišite ga u polje **Custom domain** na istoj stranici i podesite DNS zapise kod registra domena.
