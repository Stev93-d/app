# Informativa privacy — Gestione Spese

Ultimo aggiornamento: 19 dicembre 2026.

Titolare: Stev93, sviluppatore di Gestione Spese. Contatto: [sr.devs93@gmail.com](mailto:sr.devs93@gmail.com).

## In breve

Gestione Spese non ha server e non raccoglie dati. Movimenti, conti, categorie,
estratti conto importati e modelli di intelligenza artificiale restano sul tuo
telefono. Lo sviluppatore non vede né riceve alcun dato.

## Dati sul dispositivo

- **Archivio**: movimenti, conti, categorie, profili di import e impostazioni sono
  salvati in un database cifrato sul telefono. La chiave è custodita nel Keystore
  di Android.
- **Estratti conto**: il file che scegli viene letto sul telefono; non viene caricato
  da nessuna parte.
- **Scontrini**: scatti la foto o scegli una singola immagine dal selettore di sistema;
  il testo viene letto sul telefono (ML Kit, offline). L'app non ha accesso alla tua
  galleria.
- **Voce**: si usa prima il riconoscimento vocale sul telefono; se il telefono non
  ha la lingua italiana offline, il riconoscimento vocale di sistema (Google) può
  elaborare l'audio secondo le sue condizioni.
- **Intelligenza artificiale**: facoltativa. Il modello (Gemma 4 di Google, licenza
  Apache 2.0) si scarica una volta da Hugging Face e poi funziona senza internet;
  le frasi non lasciano il telefono.

## Assistente di sistema (Gemini)

Sui telefoni con Android 16 o superiore puoi chiedere a Gemini di registrare una spesa o di
dirti saldi, spese del mese e conguaglio di famiglia. Succede solo se attivi Gestione Spese
nelle app collegate di Gemini e glielo chiedi tu. In quel caso i dati della richiesta e della
risposta (per esempio importo e descrizione della spesa, o i totali richiesti) vengono
elaborati da Gemini secondo l'informativa di Google. L'app non salva niente senza la tua
conferma. Senza Gemini attivo non esce nulla dal telefono.

## Famiglia

Se abbini altri telefoni (con un QR), i dispositivi si scambiano i dati
direttamente, con messaggi cifrati da telefono a telefono, senza passare da
server dello sviluppatore. Agli altri membri arrivano solo le spese marcate come
famigliari, i versamenti di conguaglio e il totale annuo delle tue entrate. I tuoi
altri dispositivi ricevono tutto.

## Backup

I backup sono file cifrati con una password che scegli tu, salvati dove decidi
(Drive, mail, computer). Senza la password non sono leggibili, nemmeno dallo
sviluppatore.

## Connessioni a internet

L'app usa internet solo per scaricare, su tua richiesta, il modello di
intelligenza artificiale. Non contiene pubblicità, analisi d'uso o tracciamento,
e non usa l'ID pubblicità.

## Acquisto

L'app si acquista su Google Play. Il pagamento è gestito da Google: lo sviluppatore
riceve solo i dati aggregati delle vendite, non i tuoi dati di pagamento.

## I tuoi diritti

Tutti i dati sono sotto il tuo controllo: puoi esportarli (Excel, CSV, backup),
cancellarli dall'app o disinstallarla per eliminarli del tutto. Lo sviluppatore non
ne possiede copie, quindi non può né consultarli né cancellarli per te.

## Modifiche

Se l'informativa cambia, la nuova versione viene pubblicata su questa pagina con la
data aggiornata.

## Contatti

Per domande: [sr.devs93@gmail.com](mailto:sr.devs93@gmail.com).
