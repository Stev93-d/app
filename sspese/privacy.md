# Informativa privacy — sSpese

Ultimo aggiornamento: 28 dicembre 2026.

Titolare: Stev93, sviluppatore di sSpese. Contatto: [sr.devs93@gmail.com](mailto:sr.devs93@gmail.com).

## In breve

sSpese non ha server. Movimenti, conti, categorie ed estratti conto importati restano
sul tuo telefono: lo sviluppatore non li vede e non riceve alcun dato. La libreria di Google
che legge scontrini e codici QR manda a Google solo dati tecnici (vedi più sotto).

## Dati sul dispositivo

- **Archivio**: movimenti, conti, categorie, profili di import e impostazioni sono
  salvati in un database cifrato sul telefono. La chiave è custodita nel Keystore
  di Android.
- **Estratti conto**: il file che scegli viene letto sul telefono; non viene caricato
  da nessuna parte.
- **Scontrini**: scatti la foto o scegli una singola immagine dal selettore di sistema;
  il testo viene letto sul telefono, da sHomeCore se è installato, altrimenti da ML Kit.
  Il testo letto resta nel database cifrato insieme al movimento, la foto no. L'app non ha
  accesso alla tua galleria.
- **Voce**: si usa prima il riconoscimento vocale sul telefono; se il telefono non
  ha la lingua italiana offline, il riconoscimento vocale di sistema (Google) può
  elaborare l'audio secondo le sue condizioni.
- **Intelligenza artificiale**: facoltativa. Il modello sta in un'altra app di
  Stev93, sHomeCore, e funziona senza internet: la frase da leggere passa direttamente da
  un'app all'altra dentro il telefono e non viene conservata.

- **Notifiche**: facoltative. Scadenze e budget si controllano sul telefono; gli importi
  non compaiono a schermo bloccato, se nelle impostazioni di Android nascondi i
  contenuti sensibili.

## Assistente di sistema (Gemini)

Sui telefoni con Android 16 o superiore puoi chiedere a Gemini di registrare una spesa o di
dirti saldi, spese del mese e conguaglio di famiglia. Succede solo se attivi sSpese
nelle app collegate di Gemini e glielo chiedi tu. In quel caso i dati della richiesta e della
risposta (per esempio importo e descrizione della spesa, o i totali richiesti) vengono
elaborati da Gemini secondo l'informativa di Google. L'app non salva niente senza la tua
conferma. Senza Gemini attivo non esce nulla dal telefono.

## Famiglia

Se abbini altri telefoni (con un QR), i dispositivi si scambiano i dati
direttamente, con messaggi cifrati da telefono a telefono, senza passare da
server dello sviluppatore. Agli altri membri arrivano solo le spese marcate come
famigliari, i versamenti di conguaglio e il totale annuo delle tue entrate; dei tuoi
conti sanno quanti sono, non nome e saldo. I testi dell'estratto conto non escono. I tuoi
altri dispositivi ricevono tutto.

## Backup

I backup sono file cifrati con una password che scegli tu, salvati dove decidi
(Drive, mail, computer). Senza la password non sono leggibili, nemmeno dallo
sviluppatore.

## Connessioni a internet

I tuoi dati non passano da internet: la rete serve solo ai telefoni della famiglia per
scambiarseli tra loro. L'app non contiene pubblicità, analisi d'uso o tracciamento,
e non usa l'ID pubblicità.

## Dati tecnici raccolti da Google

Per leggere il testo degli scontrini e i codici QR l'app usa ML Kit di Google, che lavora sul
telefono ma manda a Google dati tecnici sul suo funzionamento: modello del telefono, versione
dell'app, tempi, errori e un codice dell'installazione. Non comprendono le immagini, i testi
letti né le tue spese, e non si possono disattivare. Dettagli:
https://developers.google.com/ml-kit/android-data-disclosure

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
