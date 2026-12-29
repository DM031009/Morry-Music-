# 💿 Giradischi

Un lettore musicale web per iPhone, in **un unico file HTML**. Carichi i brani che hai nei File del telefono, crei le tue playlist e li ascolti come in un'app tipo Spotify, ma con la tua musica. Nessun server, nessun account, nessuna dipendenza.

## Funzioni

- **Libreria** con ricerca (ignora maiuscole e accenti)
- **Avvio rapido**: "▶ In ordine" e "🔀 Casuale" fanno partire tutta la libreria con un tocco
- **Playlist** personalizzate e una playlist **Preferiti** con il cuore ♥
- **Riordino** dei brani trascinandoli con la maniglia ≡
- **Ripetizione**: tutta la playlist, solo il brano, oppure disattivata. Casuale incluso
- **Copertine** lette dai file (MP3 con tag ID3, M4A) oppure scelte a mano dalle foto con **📷 Imposta copertina** nel menu ⋯ del brano
- **Timer di spegnimento**: durata da 5 minuti a 12 ore a scatti di 5, orario scelto oppure fine del brano
- **Riprende da dove eri**: l'app ricorda playlist, brano e punto esatto, e alla riapertura è pronta con un tocco su play
- **Riproduzione in background** e a schermo bloccato
- **Controlli di sistema**: schermata di blocco, tasti del volante e schermata "In riproduzione" di CarPlay (play, pausa, stop, precedente, successivo)
- **Modalità Auto 🚗**: pulsanti e scritte più grandi, comodi quando il telefono è su un supporto
- Tema chiaro e scuro automatico

## Pubblicare su GitHub Pages

1. Crea un repository su GitHub.
2. Carica `index.html` (insieme a `README.md` e `LICENSE`) nella radice del repository.
3. Vai su **Settings → Pages**, scegli il branch `main` e la cartella `/ (root)`, poi salva.
4. Dopo qualche istante l'app è online all'indirizzo `https://<tuo-utente>.github.io/<repository>/`.

Per aggiornarla basta sostituire `index.html` nel repository e riaprire l'app.

## Uso su iPhone

1. Apri l'indirizzo in Safari.
2. Tocca **Brani → ＋ Aggiungi** e scegli i file audio dall'app File.
3. Per averla come app, usa **Condividi → Aggiungi a Home**.
4. Avvia un brano o una playlist, poi puoi bloccare lo schermo: la musica continua e i comandi restano disponibili.

### In auto

L'app non ha una propria schermata su CarPlay, perché CarPlay accetta solo app native approvate da Apple. L'audio però arriva in auto e si controlla dal volante o dalla schermata "In riproduzione", dove compaiono titolo, copertina e nome della playlist.

1. Collega il telefono all'auto.
2. Apri l'app e avvia un brano, una playlist oppure "▶ In ordine" / "🔀 Casuale".
3. Blocca lo schermo: da qui in poi usa i tasti del volante.

La scelta di brani e playlist si fa dal telefono. Se il telefono è rimasto in pausa a lungo, iOS può addormentare l'app: riaprila e tocca play una volta.

## Dove sono i dati

Tutto resta **sul tuo dispositivo**, nel browser:

| Dato | Dove |
| --- | --- |
| Brani e copertine | IndexedDB |
| Playlist, Preferiti, ripetizione, ultimo ascolto | localStorage |

Ogni browser e ogni dispositivo ha la propria libreria. Cancellando i dati del sito dalle impostazioni di Safari si perdono brani e playlist, e il browser può eliminarli se lo spazio scarseggia.

## Limiti noti

- I formati supportati sono quelli che Safari sa riprodurre (per esempio MP3, M4A/AAC, WAV).
- Le copertine si leggono in automatico solo da MP3 e M4A. Per gli altri formati puoi sceglierle dalle foto.
- Non c'è un visualizzatore audio: su iOS i sistemi che lo rendono possibile possono interrompere la musica in background.
- La posizione del brano non viene mostrata sulla schermata di blocco: con quella, iOS mostra i salti di 10 secondi al posto di precedente e successivo.
- L'ordine nuovo di una playlist vale dalla prossima volta che la avvii.

## Struttura

```
index.html   # tutta l'app: HTML, CSS e JavaScript
README.md
LICENSE
```

## Licenza

Distribuito con licenza [MIT](LICENSE). Copyright © 2026 DM031009.
