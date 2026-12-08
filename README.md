# Portfolio di Fabio Castelletto

Sito personale di Fabio Castelletto, Digital Content Creator a Trieste: presentazione, curriculum, progetti e modulo di contatto.

È il progetto finale del corso **HTML e CSS** del Master in Digital Marketing di start2impact University, scritto a mano in HTML semantico e in Sass, senza framework per il contenuto delle pagine.

- **Sito online:** <https://fabio-caste.github.io/>
- **Codice:** <https://github.com/fabio-caste/fabio-caste.github.io>

## Le pagine

| Pagina | Indirizzo | Cosa contiene |
| --- | --- | --- |
| Home | `/` | Presentazione, cosa faccio, progetti in evidenza, galleria Instagram |
| Curriculum | `/cv/` | Esperienze, formazione, competenze, strumenti e lingue |
| Curriculum in solo HTML | `/cv-html/` | Lo stesso curriculum senza un rigo di CSS, per mostrare la struttura nuda |
| Progetti | `/projects/` | Tutti i lavori, divisi per categoria e filtrabili |
| Contatti | `/contacts/` | Modulo di contatto gestito da Formspree |
| Privacy | `/privacy/` | Informativa sul trattamento dei dati |

## Struttura delle cartelle

```
fabio-caste.github.io/
├── index.html              Home
├── cv/index.html           Curriculum
├── cv-html/index.html      Curriculum in solo HTML
├── projects/index.html     Progetti
├── contacts/index.html     Contatti
├── privacy/index.html      Informativa privacy
├── site.webmanifest        Nome e icone per l'installazione su mobile
├── assets/
│   ├── sass/               Sorgenti Sass (si modificano questi)
│   │   ├── style.scss      File principale: richiama tutti i parziali
│   │   ├── _variables.scss Colori, caratteri e mixin
│   │   ├── _base.scss      Reset, caratteri e stili di base
│   │   ├── _header.scss    Intestazione e menu
│   │   ├── _hero.scss      Aperture delle pagine
│   │   ├── _sections.scss  Impaginazione delle sezioni
│   │   ├── _components.scss Pulsanti e modulo
│   │   ├── _home.scss      Sezioni della home
│   │   ├── _projects.scss  Schede e filtri dei progetti
│   │   ├── _instagram.scss Galleria Instagram
│   │   ├── _footer.scss    Footer e tasto torna su
│   │   └── _responsive.scss Regole per schermi larghi e stretti
│   ├── css/style.css       CSS generato da Sass: non si modifica a mano
│   ├── img/                Immagini, icone e favicon
│   ├── fonts/              Inter e JetBrains Mono in formato woff2
│   ├── docs/               I progetti del master in PDF
│   └── video/              Video del progetto di video editing
└── .vscode/settings.json   Impostazioni di Live Sass Compiler
```

## Come lavorare sul progetto

Il CSS non va modificato a mano: viene generato da Sass. Si modificano i file in `assets/sass/` e si ricompila.

Con l'estensione **Live Sass Compiler** di VS Code basta premere *Watch Sass* nella barra in basso: la cartella di uscita è già impostata in `.vscode/settings.json`.

Da riga di comando, con [Dart Sass](https://sass-lang.com/install) installato:

```bash
sass --watch assets/sass/style.scss assets/css/style.css --style=expanded --no-source-map
```

Per vedere il sito in locale si può usare l'estensione **Live Server** di VS Code, oppure un server qualsiasi dalla cartella del progetto:

```bash
python3 -m http.server 8000
```

## Scelte tecniche

- **HTML semantico**: `header`, `nav`, `main`, `section`, `article`, `figure`, `footer`, con `aria-label` sui gruppi di navigazione e `aria-current` sulla pagina aperta.
- **Colori come variabili CSS**: sono dichiarati una volta sola in `:root` dentro `_variables.scss`; le variabili Sass li richiamano, così nel CSS finale compare `var(--colore-link)` e il tema si può cambiare da un punto solo. Del colore di sfondo esiste anche la versione `--colore-sfondo-rgb`, con i soli numeri: serve alle sfumature e ai veli, dove quel colore va usato con una trasparenza, e fa sì che anche loro seguano il tema invece di restare fissi.
- **Indirizzi puliti**: ogni pagina è un `index.html` dentro la sua cartella, quindi l'indirizzo è `/projects/` e non `/projects.html`.
- **Immagini**: formato WebP, `width` e `height` dichiarati per evitare il salto del layout, `loading="lazy"` sotto la prima schermata e `srcset` sulle foto di apertura.
- **Caratteri serviti dal sito**: Inter e JetBrains Mono in woff2 locali, senza chiamate a Google Fonts.
- **Bootstrap 5.3.3**: usato solo per la barra di navigazione e per il menu a tendina del curriculum, caricato da CDN. Tutto il resto del sito è scritto a mano: il framework è rimasto dov'era già al lavoro e funzionava, invece di riscrivere da zero un componente collaudato come il menu che si apre sul cellulare.
- **Modulo di contatto**: gestito da Formspree, senza codice lato server.

## Crediti

Fotografie e ritratti elaborati con l'intelligenza artificiale a partire da fotografie personali, come indicato nelle didascalie. La locandina della serata di musica dal vivo contiene una foto di Beppe Piras.
