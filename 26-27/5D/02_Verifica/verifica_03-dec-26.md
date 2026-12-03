# Verifica di laboratorio di Sistemi e Reti — Classe VD — 03/12/26

## 1. Configurazione di rete della VM Linux

Avvia la VM Linux. Rileva i seguenti parametri e documentali con **screenshot leggibili** che mostrino lo strumento utilizzato e il relativo output.

- Nome dell’interfaccia collegata alla rete locale.
- Indirizzo IPv4 della VM e subnet mask, anche in notazione CIDR.
- Indirizzo IPv4 del gateway predefinito.
- Indirizzo IP del server DNS. Se la VM usa un resolver locale su loopback, individua anche l’indirizzo del resolver di rete a cui inoltra le richieste.
- Indirizzo IPv4 pubblico con cui la VM si presenta su Internet dopo il NAT.

## 2. Schema di rete

Disegna uno schema a partire dai parametri rilevati. Rappresenta la VM Linux, la rete locale, il gateway, l’uscita verso Internet, il server DNS e il server di destinazione `peano.byteriot.it`.

Riporta sullo schema gli indirizzi IP conosciuti e indica con precisione dove avviene la traduzione degli indirizzi (NAT).

## 3. Wireshark — Dal nome host all’indirizzo IP

1. Apri Wireshark sulla VM Linux. Seleziona l’interfaccia collegata alla rete del laboratorio, motiva la scelta e avvia la cattura.
2. Dal terminale, risolvi il nome host `peano.byteriot.it`. Riporta il comando utilizzato.
3. Arresta la cattura e applica un filtro di visualizzazione che isoli la richiesta e la risposta. Allega uno **screenshot leggibile** della cattura.

**Commento.** Descrivi in poche righe i dettagli più significativi dello scambio. Quale nome ha richiesto la VM? A quale indirizzo IP ha inviato la richiesta? Quale indirizzo IPv4 ha ricevuto per il nome richiesto?
___

# Esercizi bonus

## 4. Risoluzione diretta e inversa

1. Prima di eseguire i comandi, formula una previsione. Se risolvi `ciccioporpetto.byteriot.it` e poi esegui una risoluzione inversa sull’indirizzo IPv4 ottenuto, quale nome ti aspetti di ricevere? Motiva la risposta.
2. Dal terminale, usa il comando `host` per ricavare l’indirizzo IPv4 di `ciccioporpetto.byteriot.it`. Usa di nuovo `host`, questa volta passando come argomento l’indirizzo IP ottenuto.
3. Allega uno **screenshot leggibile** dei due comandi e dei relativi output.

**Commento.** Il nome restituito dalla risoluzione inversa coincide con quello di partenza? Confronta il risultato con la tua previsione. La risoluzione da nome a IP e quella da IP a nome sono sempre simmetriche?

## 5. Modifica del server DNS e analisi del traffico con Wireshark

1. Da un terminale con privilegi di amministratore, apri il file di configurazione con il comando `nano /etc/resolv.conf`. Annota la configurazione iniziale per poterla ripristinare al termine della prova.
2. Imposta `nameserver 8.8.8.8` come unica direttiva `nameserver` attiva. L’indirizzo `8.8.8.8` corrisponde al DNS pubblico di Google. Per salvare il file, premi `Ctrl+O` e conferma con `Invio`. Per uscire da `nano`, premi `Ctrl+X`.
3. Avvia la cattura in Wireshark. Dal terminale, esegui `host peano.byteriot.it` per richiedere la risoluzione del nome. Al termine del comando, arresta la cattura e applica un filtro di visualizzazione che isoli il traffico DNS relativo a `peano.byteriot.it`.
4. A quale indirizzo IP è diretta ciascuna richiesta? Da quale indirizzo IP proviene la risposta, se presente? Quale indirizzo IPv4 viene restituito per `peano.byteriot.it`? Allega uno **screenshot leggibile** in cui siano visibili il filtro applicato e i pacchetti a cui fai riferimento.

Quale comportamento ti aspettavi dopo aver impostato `8.8.8.8` come server DNS? Se osservi anomalie rispetto alla tua previsione, descrivile facendo riferimento ai pacchetti catturati o all’output di `host` e proponi una possibile causa. Se il comportamento osservato corrisponde alla tua previsione, indica quali elementi la confermano.

Al termine della prova, ripristina la configurazione iniziale di `/etc/resolv.conf`.

## 6. WHOIS — Analisi dei dati di registrazione di un dominio

1. Scegli un nome di dominio. Dal terminale, esegui `whois <dominio>`, sostituendo `<dominio>` con un dominio a tua scelta.
2. Individua nell’output le informazioni che ritieni più significative. Puoi considerare, se presenti, il registrar, le date di registrazione e di scadenza, lo stato del dominio e i server DNS indicati. Allega uno **screenshot leggibile** delle righe a cui fai riferimento.

Per ciascuna informazione scelta, riporta il valore osservato e spiega in poche parole che cosa ti permette di capire sul dominio.
