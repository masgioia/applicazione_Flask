# applicazione_Flask
creazione di un servizio Fask con Python

È un **notebook Jupyter / Google Colab** (`prima_api_flask.ipynb`, formato JSON) che crea un micro-server **Flask**, lo avvia in background sulla porta `5000`, lo espone su internet tramite un tunnel **ngrok** e verifica le risposte HTTP con `curl` (con un paio di comandi finali per ispezionare e terminare processi).

## Cosa fa, passo per passo

1. **Scrive l'applicazione (`app.py`)** tramite il magic command `%%writefile`:
   - Definisce due rotte (`GET`):
     - `/` → restituisce `{"messaggio": "Il server Flask funziona!"}`.
     - `/api/prodotti` → restituisce una lista JSON statica di prodotti (Tastiera, Mouse, Monitor).
   - Avvia il server su `0.0.0.0:5000`.
2. **Avvia il server in background** con `!python app.py > server.log 2>&1 < /dev/null &`, reindirizzando stdout/stderr su `server.log` per non bloccare la cella.
3. **Controlla l'avvio in locale** con `curl` (prima solo lo status code `200` su `/`, poi `-v` su `/api/prodotti`).
4. **Configura ngrok**:
   - Installa `pyngrok`.
   - Legge `NGROK_AUTHTOKEN` dai **Google Colab Secrets** (`google.colab.userdata`) e autentica il client.
   - Apre un tunnel HTTPS pubblico verso `localhost:5000` (`https://dollar-petunia-defiance.ngrok-free.dev`).
5. **Testa l'endpoint pubblico** con `curl` e `curl -i` (includendo gli header HTTP).
6. **Gestione processi**: controlla chi ascolta sulla porta `5000` con `!lsof -i :5000` (nell'output compare PID `5519`) e prova a terminare il PID `4148` con `!kill 4148` (un residuo di una sessione precedente o un refuso rispetto a `5519`).

## Librerie, framework e strumenti utilizzati

| Categoria | Nome | Ruolo nel notebook |
|---|---|---|
| **Framework web** | **Flask** | Definizione delle rotte HTTP e serializzazione JSON (`jsonify`). |
| **Server WSGI / HTTP** | **Werkzeug** | Motore di sviluppo/HTTP usato sotto il cofano da Flask (visibile negli header di risposta). |
| **Tunneling / Esposizione** | **pyngrok** (client di **ngrok**) | Crea il tunnel HTTPS pubblico verso la porta locale `5000`. |
| **Libreria standard Python** | `getpass` | Importata per eventuale inserimento interattivo del token (poi commentata in favore dei Secrets). |
| **Ambiente / Runtime** | **Google Colab** (`google.colab.userdata`) | Esecuzione del notebook e recupero sicuro di `NGROK_AUTHTOKEN`. |
| **Utility shell / CLI** | `curl`, `lsof`, `kill`, `python` | Test HTTP locali/remoti, verifica porte e gestione processi in background. |

## Note pratiche da tenere a mente

- **Solo per test/didattica**: il server di sviluppo Flask + tunnel ngrok non è adatto a produzione (manca un server WSGI/ASGI dedicato, autenticazione, gestione errori e persistenza dati).
- **Sicurezza del token**: il passaggio a `userdata.get("NGROK_AUTHTOKEN")` è una buona pratica rispetto a `getpass` in chiaro; l'URL pubblico mostrato negli output è effimero/legato alla sessione del tunnel.
