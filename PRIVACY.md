# Informativa sulla privacy di Skyplan

Ultimo aggiornamento: 22 dicembre 2026 · Versione pubblicata: <https://cesa028.github.io/skyplan-web/privacy.html>

Skyplan è un'app gratuita e open source per pianificare i voli con il drone, sviluppata da Cesa028.
Esiste come **sito web** (funzioni limitate) e come **app per Windows e per Android**.
Non ha server propri: l'autore non riceve, non vede e non conserva nessun dato degli utenti.

## Dati salvati sul dispositivo
Impostazioni, soglie, luoghi e note, droni, logbook e promemoria restano sul dispositivo
(nel browser per il sito, nella memoria dell'app per Windows e Android).

## Sito web
Il sito **non offre l'accesso con Google e non sincronizza nulla**: tutto resta nel browser.

## App Windows e Android: accesso con Google (facoltativo)
Solo nelle app, se scegli di accedere con Google, Skyplan:
- legge **nome e indirizzo email** del tuo account (`openid`, `email`, `profile`), solo per mostrarti con quale account sei collegato;
- usa il permesso **`drive.appdata`** per salvare un solo file con i tuoi dati nella cartella nascosta dell'app nel **tuo** Google Drive.
  Skyplan non può vedere, leggere o modificare gli altri file del tuo Drive.

Questi dati viaggiano solo tra il tuo dispositivo e il tuo account Google. Non vengono inviati all'autore né a terzi,
non vengono venduti e non sono usati per pubblicità, profilazione o addestramento di modelli di IA.
Su Windows il token di accesso è custodito in Gestione credenziali di Windows.

L'uso dei dati ricevuti dalle API di Google rispetta le
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
compresi i requisiti di uso limitato (Limited Use).

Per uscire: Impostazioni → Esci (puoi cancellare anche la copia su Drive). Per revocare l'accesso:
<https://myaccount.google.com/permissions>.

## Altri servizi contattati
- **Open-Meteo**: coordinate del luogo scelto, per il meteo.
- **Photon / OpenStreetMap** e, in alternativa, **Open-Meteo Geocoding**: nome del luogo cercato e posizione del luogo attivo.
- **NOAA SWPC**: download dei dati pubblici dell'indice Kp, senza inviare dati.
- Solo app Windows: **Servizio Meteo dell'Aeronautica Militare**: coordinate del luogo, per il confronto delle previsioni.
- Solo app: **GitHub**, per controllare e scaricare gli aggiornamenti, senza dati tuoi.

## Dati che restano solo sul dispositivo nelle app
- Utente e password **D-Flight** (facoltativi): in Gestione credenziali di Windows o nel Keystore di Android, inviati solo a d-flight.it. Non sincronizzati.
- **Blocco dell'app** (impronta, volto, PIN, passkey): gestito da Windows o Android.
- **Notifiche** dei promemoria: programmate sul dispositivo.

Nessuna pubblicità, nessun analytics, nessun cookie di tracciamento.

## Contatti
<https://github.com/Cesa028/skyplan-web/issues>
