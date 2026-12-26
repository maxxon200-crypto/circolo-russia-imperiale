# circolo-russia-imperiale
Sito del Circolo Internazionale Amici della Russia Imperiale - Terza Roma

## Pagamenti e donazioni PayPal

Il riquadro «Unisciti a noi» compare in fondo alla homepage e sotto le quote di
Tesseramento. «Iscriviti al club» porta alla domanda di adesione; «Fai una
donazione» apre il collegamento PayPal fornito dal titolare. I due box funzionano
anche senza JavaScript. Testi e pulsanti sono disponibili in italiano, inglese
e russo tramite `js/i18n.js` e sono condivisi con il promemoria.

`js/main.js` mostra un promemoria non modale dopo 20 secondi dalla prima pagina
della visita, una sola volta per sessione della scheda (`sessionStorage`, chiavi
`circolo.paypal.startedAt` e `circolo.paypal.shown`). Compare anche con il banner
cookie aperto, disponendosi sopra di esso senza sovrapporlo; la posizione segue
la sua altezza. Attende la chiusura del menu mobile o dei sottomenu e non
interrompe i moduli.
Il popup e unico e riusa i testi del dizionario, senza copie delle frasi nel JS.
Si chiude con la X o Escape e non sposta il focus all'apertura. Nessun SDK,
iframe, tracciamento o richiesta a PayPal: la pagina esterna si apre in una nuova
scheda soltanto quando l'utente seleziona il pulsante. Non conferma iscrizioni
né pagamenti, e non modifica le quote associative.

## Sottomenu di navigazione

Chiesa e Partnership usano sottomenu nativi `details` / `summary`, attivabili
con mouse, tastiera e tocco. I collegamenti portano alle sezioni delle pagine
esistenti; non creano nuove pagine. Si apre un sottomenu alla volta: Escape,
un clic esterno o la scelta di un collegamento lo chiudono. Nel menu mobile
le sottovoci restano in colonna e il pannello scorre se lo spazio è limitato.

## SEO statico e scoperta dei contenuti

### Domanda di adesione online

La pagina Tesseramento usa il servizio Web3Forms già configurato, senza nuovi
servizi, database o cambi di destinatario. La domanda richiede tutti i campi
tranne titoli e gradi; i campi aggiunti sono inclusi nel corpo dell'email.
Telefono e data di nascita sono verificati nel browser; la validazione client
non sostituisce le verifiche della Segreteria. Il PDF cartaceo è stato rimosso.
Le email di adesione includono anche un riepilogo di indirizzo postale e
residenza nel campo `message`, con la nota sui dati necessari alla spedizione.
I campi separati restano presenti; il modulo Contatti mantiene il formato
precedente. I test verificano il contenuto della richiesta intercettata:
la ricezione e la visualizzazione in Register richiedono una verifica reale.
La conferma dell'invio rimanda alle quote: non attesta né il pagamento né
l'accettazione dell'adesione e non aggiunge automaticamente a gruppi o chat.

Su richiesta del cliente, i segnaposto di identità, sede e data sono stati
rimossi dalle informative senza inventare dati. Prima della pubblicazione va
comunque verificata l'identificazione del titolare, oltre a base giuridica,
conservazione e accordi con il fornitore. La sola rimozione dei segnaposto non
completa l'informativa. Le descrizioni tecniche aggiornate non sono una
certificazione di conformità. Il destinatario effettivo e la consegna delle
email vanno verificati nel pannello Web3Forms: non si deducono dal link mailto.
I test browser intercettano gli invii e non inviano domande o pagamenti reali.

Il sito resta HTML/CSS/JavaScript statico: nessun servizio di ricerca, database,
dipendenza runtime o configurazione DNS aggiunti.

- `sitemap.xml`: tutte e sole le pagine HTML canoniche indicizzabili e le immagini
  presenti nel loro contenuto principale. Esclude pagine di conferma, 404,
  area riservata in preparazione e articolo di Messina ancora incompleto.
- `robots.txt`: consente la scansione delle pagine e degli asset. Le pagine
  escluse dall'indice restano raggiungibili perché i crawler leggano `noindex`.
  Non sostituisce autenticazione o una politica sui permessi di addestramento AI.
- `llms.txt`: guida sintetica al Circolo e alle fonti pubbliche, incluso il Word
  originale richiesto dal cliente. È una proposta per strumenti AI, non un fattore
  di ranking Google o una garanzia di traffico.
- JSON-LD statico: identità del Circolo, sito, pagine, argomenti, breadcrumb,
  articoli, eventi e raccolte di contenuti. Le relazioni corrispondono a contenuti
  e link già visibili; non sono un motore di ricerca semantico interno al sito.

I testi, le immagini e i fatti editoriali già presenti nell'HTML restano la fonte
dei dati. Per aggiungere una pagina indicizzabile, registrare anche il percorso,
il genitore effettivo e gli argomenti in `strumenti/seo-build.cjs`, quindi eseguire:

```powershell
node strumenti/seo-build.cjs --write
node strumenti/seo-build.cjs --check
python strumenti/seo-audit.py
node strumenti/translation-audit.cjs
node strumenti/gallery-audit.cjs
node strumenti/attualita-audit.cjs
node strumenti/payment-audit.cjs
node strumenti/membership-audit.cjs
```

`--write` rigenera soltanto dati di scoperta e markup nel `head`: non cambia il
`body`, il design, i moduli o la navigazione. `--check` non scrive file e fallisce
se gli output non sono aggiornati. L'audit usa i parser HTML/XML della libreria
standard Python e verifica copertura, file, immagini, dati semantici, contatti e
reciprocità degli hreflang. Non c'è un build applicativo o TypeScript nel progetto.

Non vengono inventati `lastmod`, autori, date di pubblicazione, recensioni o URL
di lingua. Attualmente solo il resoconto del convegno del 1812 ha tre URL autonomi
IT/EN/RU; le altre traduzioni dipendono dal selettore JavaScript e condividono
l'URL italiano. Aggiungere URL linguistici statici per tutto il sito richiederebbe
una scelta separata su routing e manutenzione delle traduzioni.

Dopo una pubblicazione autorizzata, verificare che `/sitemap.xml`, `/robots.txt`
e `/llms.txt` rispondano HTTP 200 dal dominio canonico, quindi inviare la sitemap
in Google Search Console e Bing Webmaster Tools negli account del proprietario.
Misurare impression, clic e pagine indicizzate: l'indicizzazione e il traffico non
sono garantiti dai file. Le informative legali richiedono la verifica del
titolare; questo intervento non inventa dati legali.

Controllo del 3 novembre 2026: sia `www.amicidellarussia.it` sia il dominio
lungo rispondono HTTP 200; entrambi dichiarano il dominio lungo come canonico.
Non sono stati cambiati domini, DNS o redirect. Un eventuale passaggio al
dominio breve richiede una scelta esplicita e un piano di consolidamento.
I metadata di condivisione sono ora generati da titolo e descrizione di pagina
per evitare versioni discordanti. `llms.txt` descrive il nuovo flusso di adesione
e i recapiti pubblici, ma non invia URL a Google o Bing e non garantisce traffico.

Riferimenti: [Google: sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap),
[robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro),
[versioni localizzate](https://developers.google.com/search/docs/specialty/international/localized-versions),
[AI e SEO](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide),
[proposta llms.txt](https://llmstxt.org/).
