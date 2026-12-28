# 💿 Giradischi

Un lettore musicale web per iPhone, in **un unico file HTML**. Carichi i brani che hai nei File del telefono, crei le tue playlist e li ascolti come in un'app tipo Spotify, ma con la tua musica. Nessun server, nessun account, nessuna dipendenza.

## Funzioni

- **Libreria** con ricerca (ignora maiuscole e accenti)
- **Playlist** personalizzate e una playlist **Preferiti** con il cuore ♥
- **Riordino** dei brani trascinandoli con la maniglia ≡
- **Ripetizione**: tutta la playlist, solo il brano, oppure disattivata. Casuale incluso
- **Copertine** lette dai file (MP3 con tag ID3, M4A)
- **Timer di spegnimento**: durata da 5 minuti a 12 ore a scatti di 5, orario scelto oppure fine del brano
- **Riproduzione in background** e a schermo bloccato
- **Controlli di sistema**: schermata di blocco, tasti del volante e schermata "In riproduzione" di CarPlay (play, pausa, precedente, successivo)
- Tema chiaro e scuro automatico

## Pubblicare su GitHub Pages

1. Crea un repository su GitHub.
2. Carica `index.html` (insieme a `README.md` e `LICENSE`) nella radice del repository.
3. Vai su **Settings → Pages**, scegli il branch `main` e la cartella `/ (root)`, poi salva.
4. Dopo qualche istante l'app è online all'indirizzo `https://<tuo-utente>.github.io/<repository>/`.

Per aggiornarla basta sostituire `index.html` nel repository.

## Uso su iPhone

1. Apri l'indirizzo in Safari.
2. Tocca **Brani → ＋ Aggiungi** e scegli i file audio dall'app File.
3. Per averla come app, usa **Condividi → Aggiungi a Home**.
4. Avvia un brano o una playlist, poi puoi bloccare lo schermo: la musica continua e i comandi restano disponibili.

### In auto

L'app non ha una propria schermata su CarPlay, perché CarPlay accetta solo app native approvate da Apple. L'audio però arriva in auto: avvia la musica dal telefono, poi usa i tasti del volante o la schermata "In riproduzione". La scelta di brani e playlist si fa dal telefono.

## Dove sono i dati

Tutto resta **sul tuo dispositivo**, nel browser:

| Dato | Dove |
| --- | --- |
| Brani e copertine | IndexedDB |
| Playlist, Preferiti, modalità di ripetizione | localStorage |

Ogni browser e ogni dispositivo ha la propria libreria. Cancellando i dati del sito dalle impostazioni di Safari si perdono brani e playlist, e il browser può eliminarli se lo spazio scarseggia.

## Limiti noti

- I formati supportati sono quelli che Safari sa riprodurre (per esempio MP3, M4A/AAC, WAV).
- Le copertine si leggono solo da MP3 e M4A.
- Non c'è un visualizzatore audio: su iOS i sistemi che lo rendono possibile possono interrompere la musica in background.
- L'ordine nuovo di una playlist vale dalla prossima volta che la avvii.

## Struttura

```
index.html   # tutta l'app: HTML, CSS e JavaScript
README.md
LICENSE
```

## Licenza

Distribuito con licenza [MIT](LICENSE). Copyright © 2026 DM031009.
