# pesentiEsp32ClientParcheggio
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/pesentiEsp32ClientParcheggio)

> ⚠️ this repo is part of a group of repo that connect together so use to have a better understanding of the system before seeing this repo: https://github.com/Laaouatni/pesentiSmartParkingSystem

Firmware PlatformIO per la scheda ESP32 che fa da client hardware del progetto
di parcheggio Pesenti. Si collega alla rete Wi-Fi e al middleware WebSocket,
riceve gli aggiornamenti di stato dei posti dalla camera e i comandi
`ingresso` / `uscita` dal telecomando web. In base ai messaggi ricevuti,
aggiorna una striscia NeoPixel e muove i due servomotori dei cancelli.

Questo repository contiene il firmware del dispositivo, non l'intero sistema:
la rilevazione delle aree di parcheggio, il telecomando e il server WebSocket
sono componenti separati.

## Ruolo nel sistema

```mermaid
flowchart LR
    Camera["App camera<br/>analisi dei posti"] -->|"slotsCameraInput:0,1,..."| Server["Middleware<br/>WebSocket broadcast"]
    Remote["Telecomando web<br/>ingresso:1 / uscita:0"] --> Server
    Server -->|"stati posti e comandi"| ESP["ESP32 client"]
    ESP -->|"stato posti"| LEDs["Striscia NeoPixel<br/>9 indicatori"]
    ESP -->|"comandi cancello"| Servos["Servomotore ingresso<br/>Servomotore uscita"]
```

Il server inoltra i messaggi WebSocket ai client connessi. Il firmware si
collega via WebSocket sicuro (`wss`) e consuma i messaggi ricevuti; il codice
presente non invia aggiornamenti applicativi dall'ESP32 al server.

### Componenti correlati

- [App camera e rilevamento dei posti](https://github.com/Laaouatni/pesentiCameraParcheggioApp)
- [Telecomando web dei cancelli](https://github.com/Laaouatni/pesentiTelecomandoParcheggio)
- [Middleware WebSocket Node.js](https://github.com/Laaouatni/pesentiNodeJsWsMiddleware)
- [Repository contenitore del sistema](https://github.com/Laaouatni/pesentiSmartParkingSystem)

### Documentazione del progetto

Il progetto è documentato anche con materiali che descrivono l'intero sistema e
le fasi di sviluppo:

- [Documento di progetto e diario dello sviluppo](https://docs.google.com/document/d/1FFdVeKuMIhmwBgXV3jw8s4W6VjJ6XbyIKw_SbB01VEA/edit?usp=drivesdk)
- [Video dimostrativo](https://drive.google.com/file/d/1PUMeuo5cah0uh3Rg1nmGI6J3yx-ZBISG/view?usp=drivesdk#t=240)
- [Cartella con video e materiali](https://drive.google.com/drive/folders/1ncvyAmWnHh66GQ1X4D6j5L6-yxsa5lMu)

Il video è indicato dal minuto 4. Questi materiali riguardano il progetto
completo, non soltanto il firmware ESP32.

## Funzionamento implementato

### Connessione

Durante `setup()` il firmware:

1. inizializza la striscia NeoPixel, ne imposta la luminosità e spegne tutti i
   pixel;
2. avvia la porta seriale a `115200` baud;
3. si collega al Wi-Fi;
4. apre una connessione WebSocket su TLS alla porta `443` del server configurato
   e registra la funzione di ricezione.

`loop()` mantiene attivo il client WebSocket chiamando `wsClient.loop()`.
L'host del servizio è attualmente scritto direttamente in `src/main.cpp`:
`pesentiws-43f6274c0f11.herokuapp.com`.

### Stato dei posti e LED

Il firmware riconosce il messaggio `slotsCameraInput`. La camera invia una
stringa simile a:

```text
slotsCameraInput:0,1,0,0,1,0,0,1,0
```

La parte dopo i due punti contiene lo stato di ciascun posto: `0` significa
libero e `1` occupato. Il firmware usa i caratteri agli indici `0, 2, 4, ...`
per leggere i valori separati da virgole. `0` accende il relativo indicatore
in verde; ogni altro carattere lo accende in rosso.

La configurazione attuale usa nove indicatori su una striscia da 60 LED:

| Elemento | Configurazione |
| --- | --- |
| Numero di posti gestiti | 9 |
| Pin dati NeoPixel | GPIO 4 |
| Numero di LED dichiarati | 60 |
| Luminosità impostata | 10 |
| Indici LED per i posti | `50, 47, 43, 30, 26, 23, 10, 6, 3` |
| Stato libero | Verde |
| Stato occupato | Rosso |

Gli indici sono codificati nel firmware e rappresentano la disposizione fisica
scelta per la striscia: modificarli se l'ordine o il cablaggio dei LED cambia.

### Comandi dei cancelli

I messaggi del telecomando seguono il formato `chiave:valore`:

| Messaggio | Effetto |
| --- | --- |
| `ingresso:1` | Porta il cancello d'ingresso a 90° (aperto). |
| `ingresso:0` | Porta il cancello d'ingresso a 0° (chiuso). |
| `uscita:1` | Porta il cancello d'uscita a 90° (aperto). |
| `uscita:0` | Porta il cancello d'uscita a 180° (chiuso). |

Pin e angoli sono definiti in `src/main.cpp` e
`lib/LaaCancello/src/LaaCancello.cpp`:

| Attuatore | Pin del segnale | Angolo aperto | Angolo chiuso |
| --- | --- | ---: | ---: |
| Cancello d'ingresso | GPIO 15 | 90° | 0° |
| Cancello d'uscita | GPIO 2 | 90° | 180° |

Il comando con valore esattamente `1` apre il cancello; gli altri valori
richiedono la posizione di chiusura. Dopo aver inviato la posizione, il
firmware scollega il servo dopo circa 250 ms tramite `Ticker`, così da non
lasciare il motore alimentato continuamente.

La chiusura automatica dopo un intervallo è gestita dal telecomando web, non
da questo firmware: il client ESP32 esegue il comando ricevuto e non mantiene
un proprio timer di apertura del cancello.

### Formato e instradamento dei messaggi

La libreria `LaaWifiWs` separa la prima parte del payload al carattere `:` e
passa chiave e valore alla callback:

- `slotsCameraInput` viene gestito per aggiornare i LED;
- tutti gli altri messaggi vengono inoltrati a `LaaCancello`;
- `LaaCancello` riconosce `ingresso` e `uscita` e ignora le altre chiavi.

La callback ignora payload vuoti e il payload `/`. Il codice attuale non
controlla il tipo di evento WebSocket e non valida in modo completo il formato
del payload: la comunicazione presuppone messaggi testuali corretti secondo il
protocollo descritto sopra.

## Struttura del codice

```text
.
├── platformio.ini
├── src/
│   └── main.cpp
└── lib/
    ├── LaaCancello/
    │   └── src/
    │       ├── LaaCancello.cpp
    │       └── LaaCancello.h
    └── LaaWifiWsBoiderplate/
        └── src/
            ├── LaaWifiWsBoiderplate.cpp
            └── LaaWifiWsBoiderplate.h
```

- `src/main.cpp` configura i pin, i colori, la mappa dei LED e collega i
  callback.
- `LaaWifiWsBoiderplate` inizializza seriale, Wi-Fi e WebSocket e converte i
  messaggi ricevuti in coppie chiave/valore.
- `LaaCancello` rappresenta i due cancelli, interpreta i comandi e gestisce
  l'aggancio e lo sgancio dei servomotori.
- `platformio.ini` seleziona la scheda e le librerie esterne.

## Hardware e dipendenze

La configurazione PlatformIO attuale è:

- **Platform:** `espressif32`
- **Board:** `esp32dev`
- **Framework:** Arduino
- **Monitor seriale:** `115200` baud

Dipendenze dichiarate in `platformio.ini`:

- `links2004/WebSockets` (`^2.6.1`)
- `adafruit/Adafruit NeoPixel` (`^1.12.5`)
- `madhephaestus/ESP32Servo` (`^3.0.6`)

Il firmware usa una striscia NeoPixel e due servi, oltre alla scheda ESP32 e a
una rete Wi-Fi con accesso al server WebSocket. La disposizione dei pin e gli
angoli sono valori di progetto: prima di collegare hardware diverso, controlla
la compatibilità con la scheda, l'alimentazione e i limiti elettrici dei
componenti. Non alimentare servi o strisce LED dai pin GPIO; usa
un'alimentazione adeguata e una massa comune con l'ESP32.

## Configurazione e avvio

### Prerequisiti

1. Installare [Visual Studio Code](https://code.visualstudio.com/) con
   l'estensione [PlatformIO IDE](https://platformio.org/install/ide?install=vscode),
   oppure installare PlatformIO Core.
2. Clonare questo repository e aprirne la directory in PlatformIO.
3. Collegare la scheda ESP32 al computer per compilare e caricare il firmware.

### Credenziali Wi-Fi

In `src/main.cpp`, prima del caricamento, sostituire i segnaposto:

```cpp
laaWifi.laaSetup(String("pesentiws-43f6274c0f11.herokuapp.com"),
                 String("nomeWifi"),
                 String("passwordWifi"));
```

Inserire SSID e password effettivi solo nell'ambiente locale di sviluppo:
non committare credenziali reali in un repository pubblico. Inoltre,
`LaaWifiWs::laaConnectToWifi` stampa al monitor seriale sia il nome della rete
sia la password; rimuovere o correggere quella stampa prima di usare
credenziali reali, per non esporle nei log.

Per cambiare server, modificare l'host passato a `laaSetup`. La connessione
TLS viene avviata con `beginSSL(host, 443, "/")`; in questo sorgente non sono
configurati certificati CA o altri parametri TLS personalizzati.

### Compilazione, caricamento e monitor

Dalla directory del progetto:

```bash
pio run
pio run --target upload
pio device monitor --baud 115200
```

Con l'estensione PlatformIO si possono eseguire le stesse operazioni con i
comandi Build, Upload e Monitor dalla barra di stato. La porta seriale
dipende dal sistema e dalla scheda collegata; se necessario, selezionarla
nella configurazione locale di PlatformIO.

## Contesto e decisioni progettuali

Il firmware è nato come parte di un prototipo scolastico di parcheggio
automatizzato con nove posti disposti in una griglia 3×3. Il layout fisico fu
scelto anche per poter rappresentare i posti come una matrice nel software.
L'area inferiore era riservata ai due cancelli, realizzati con servomotori e
bracci stampati in 3D.

Inizialmente il gruppo valutò una fotocellula per ogni posto. Le prove con le
macchinine mostrarono che la base nera rendeva la rilevazione poco affidabile;
la fotocamera dello smartphone divenne quindi il sensore, con l'analisi dei
pixel eseguita nel browser. Questa scelta mantiene l'elaborazione delle
immagini fuori dall'ESP32, che si occupa invece degli attuatori e degli
indicatori.

Durante lo sviluppo del sistema sono state documentate anche queste decisioni:

- **Elaborazione video mobile:** `MediaStreamTrackProcessor` è stato
  sperimentato, ma su alcuni telefoni Android causava rallentamenti o arresti.
  Dopo aver isolato l'API con una prova minima, il progetto è tornato
  all'acquisizione tramite elemento `video`.
- **Comunicazione:** l'approccio basato su richieste HTTP frequenti è stato
  sostituito da WebSocket dopo problemi di blocco dell'ESP32 durante le prove.
  La frammentazione dei messaggi è stata un aspetto affrontato durante lo
  sviluppo; il firmware attuale, però, non ricompone esplicitamente i
  frammenti e la callback non filtra il tipo di evento WebSocket.
- **Movimento dei servi:** `delay()` avrebbe sospeso il resto del programma;
  il progetto ha quindi sperimentato `Ticker` e `.once_ms()` per programmare
  lo sgancio senza un'attesa bloccante.
- **Calibrazione meccanica:** un braccio montato in posizione errata sembrava
  un problema software; la correzione consisteva nel portare il servo a zero
  prima di fissare il braccio.
- **Vincoli dell'ambiente scolastico:** non essendo disponibile npm, è stata
  sperimentata una piccola libreria di componenti JavaScript. Era
  un'esplorazione separata e non è stata inserita nell'app della fotocamera.

Questi punti descrivono il percorso di progettazione riportato nei materiali
del progetto; non significano che ogni esperimento sia parte del firmware
attuale.

## Sviluppo e storia

La cronologia contiene 135 commit, concentrati tra il 14 aprile e il
29 maggio 2025. I messaggi mostrano lo sviluppo progressivo del dispositivo:

- **14 aprile:** prime prove di stampa seriale, connessione Wi-Fi e ricezione
  dal server WebSocket; il parsing dei payload e il carattere `/` vengono
  investigati durante il collegamento iniziale.
- **15–16 aprile:** si consolida la lettura dal server e si continua a
  verificare la comunicazione.
- **30 aprile–6 maggio:** si sperimentano i servi e l'integrazione degli LED.
  La cronologia documenta un'incompatibilità con la libreria Servo iniziale
  e la successiva prova con `ESP32Servo`.
- **7 maggio:** vengono assegnati i pin ai cancelli e viene registrato il
  funzionamento del telecomando.
- **18–21 maggio:** si correggono e si riorganizzano parti del parsing dei
  messaggi.
- **27–29 maggio:** vengono annotate prove sulla lista degli LED e si
  rifinisce l'implementazione dei cancelli.

Molti commit sono checkpoint di lavoro (`save`); non rappresentano
necessariamente una release verificata. Un commit del 6 maggio descrive la
versione dei motori come non controllata, quindi la cronologia va letta come
diario di sviluppo e non come prova di validazione sistematica.

## Limiti noti del sorgente

- Le credenziali e l'host WebSocket sono parametri scritti direttamente nel
  sorgente; non c'è un file di configurazione ignorato da Git o una procedura
  guidata.
- La connessione Wi-Fi attende `WL_CONNECTED` in un ciclo senza timeout. Se
  SSID o password sono errati o la rete non è disponibile, `setup()` resta
  bloccato.
- La stampa seriale include la password Wi-Fi passata alla libreria.
- Il parser si aspetta messaggi strutturati con `:` e, per i posti, una lista
  di valori monocarattere separati da virgole. Non gestisce robustamente
  input malformati, numeri di posti diversi o aggiornamenti mancanti.
- Gli indici LED, i pin e gli angoli dei servi sono fissati nel codice.
- `isStillDetaching` è condiviso fra i cancelli: comandi molto ravvicinati
  possono condividere il timer di sgancio. La temporizzazione e l'interazione
  con due servi richiedono prove sull'hardware reale.
- Nel repository non sono presenti test automatici o un simulatore hardware.

La documentazione descrive il comportamento del codice attuale; non implica
che il firmware sia stato verificato su ogni revisione di scheda o
configurazione di rete.
