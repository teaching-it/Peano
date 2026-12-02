# Verifica di Sistemi e Reti – Subnetting FLSM e Cisco PT

**Classe 4D – 2 dicembre 2026**

Data la rete **192.168.42.64/26**, suddividerla in quattro sottoreti (subnet) utilizzando la tecnica **FLSM (Fixed Length Subnet Mask)**. Tutte le subnet devono avere la stessa subnet mask e la stessa capienza, cioè lo stesso numero massimo di indirizzi IP assegnabili agli host, anche se le esigenze sono differenti.

- **Subnet 1:** 8 host
- **Subnet 2:** 12 host
- **Subnet 3:** 6 host
- **Subnet 4:** 13 host

Per ogni subnet prevedere, oltre agli host indicati, un indirizzo IP per il gateway.

Per ciascuna subnet determinare:

1. Indirizzo di rete
2. Subnet mask (notazione decimale e CIDR)
3. Indirizzo di broadcast
4. Intervallo degli indirizzi IP assegnabili agli host
5. Indirizzo IP del gateway (utilizzare **l’ultimo indirizzo assegnabile**)

In **Cisco Packet Tracer**, realizzare una rete che rappresenti **almeno 2 delle subnet** richieste, collegando **almeno 2 host per ciascuna subnet** e assegnando correttamente a ogni dispositivo i parametri di configurazione IP (indirizzo IP, subnet mask e gateway predefinito).

Verificare la connettività tra due host appartenenti a **subnet differenti**, utilizzando il comando `ping` da **Command Prompt**. Ripetere il test in modalità **Simulation** e seguire il percorso della richiesta ICMP e della relativa risposta. Documentare la prova con uno screenshot della topologia e uno dell’esito del `ping`. In un breve commento, indicare gli IP dei due host, spiegare perché il mittente utilizza il gateway e descrivere il percorso osservato.

## Domande bonus

1. Scegliere due PC, A e B, appartenenti a subnet differenti. Sul solo PC A impostare come gateway un indirizzo IP utilizzabile ma libero della sua subnet. Da A eseguire un `ping` verso l’indirizzo dell’interfaccia del router collegata alla subnet di A. Poi, da B, eseguire un `ping` verso A. In modalità **Simulation**, osservare se la richiesta di B raggiunge A e se la risposta torna a B. Spiegare i risultati dei due test facendo riferimento alla subnet del destinatario e al gateway configurato su A. Ripristinare il gateway corretto e ripetere il secondo test per verificare la spiegazione.

2. **Ampliamento del laboratorio.** Nel laboratorio servito dalla **Subnet 4** sono già presenti 13 PC e ne arrivano altri 10. Un tecnico propone di passare da `/28` a `/27`. La nuova subnet avrebbe spazio per tutti i PC e per il gateway? Calcolarne l’indirizzo di rete e quello di broadcast, quindi stabilire se la modifica è compatibile con il piano di indirizzamento.

   **Occhio!** Cambiando la maschera può cambiare anche l’indirizzo di rete. Confrontare il nuovo intervallo con quelli delle altre subnet.