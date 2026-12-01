# Verifica di Sistemi e Reti – Classe VE – 01/12/26

## 1. Configurazione di rete della VM Linux

Avvia la VM Linux. Rileva i seguenti parametri di configurazione e documentali con **screenshot leggibili** che mostrino il comando/tool/client utilizzato e gli output ottenuti.

- Nome dell'interfaccia collegata alla rete locale.
- Indirizzo IP della VM e subnet mask (anche in *slash notation*)
- Indirizzo IP del gateway.
- Indirizzo IP del server DNS.
- Indirizzo IP pubblico con cui la VM si "presenta" ad Internet (oltre il NAT).

## 2. Schema di rete

- Disegna uno schema della rete a partire dai parametri rilevati. Indica VM, rete locale, gateway, uscita verso Internet, server DNS e server web di destinazione (*peano.byteriot.it*)
- Riporta sullo schema gli elementi di configurazione conosciuti, gli indirizzi IP rilevati, e indica con precisione dove agisce il NAT.

## 3. Cattura con Wireshark

- Seleziona l’interfaccia opportuna per acquisire il traffico in entrata/uscita dalla VM, motiva la scelta.
- Avvia la cattura.

## 4. Connessione al server web

- Dalla VM, usa un client a tua scelta per collegarti a `http://peano.byteriot.it`. Riporta il client utilizzato e l'esito.
- Chiudi la sessione del client, poi arresta e salva la cattura.

## 5. Analisi della sessione TCP e HTTP

- Isola la connessione applicando opportunamente uno o più filtri. Riporta il/i filtro/i e motiva la/le scelta/e.
- **Inizializzazione connessione TCP.**  Identifica e descrivi il *three-way handshake*.
- **Scambio HTTP.** Evidenzia il flusso *request <=> response*: Individua metodo, host, risorsa richiesta e codice di stato. Interpreta l'esito.
- **Chiusura TCP.** Individua chi avvia la chiusura (e perché!), commentando la sequenza osservata.

## 6. Analisi della risoluzione DNS

- Modifica o sostituisci il filtro per selezionare la richiesta DNS relativa a `peano.byteriot.it` e la risposta corrispondente.
- Identifica gli interlocutori, le porte e il protocollo di trasporto coinvolti.

## Consegna su Classroom

Carica **un unico file** con schema di rete, screenshot e commenti.
