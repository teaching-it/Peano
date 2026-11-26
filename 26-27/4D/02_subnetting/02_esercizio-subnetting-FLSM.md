# Esercizio – Subnetting FLSM (Fixed Length Subnet Mask)

In **Cisco Packet Tracer**, realizzare una rete che rappresenti **almeno 3 delle subnet** richieste, collegando **almeno 2 host per ciascuna subnet** e assegnando correttamente a ogni dispositivo i parametri di configurazione IP (indirizzo IP, subnet mask e gateway predefinito).

Verificare la connettività tra gli host appartenenti alla stessa subnet e a subnet differenti, utilizzando il comando `ping` da **Command Prompt**.

Data la rete **192.168.42.0/24**, suddividerla in otto sottoreti (subnet) utilizzando la tecnica **FLSM (Fixed Length Subnet Mask)**: tutte le subnet devono avere la stessa subnet mask e la stessa capienza, cioè lo stesso numero massimo di indirizzi IP assegnabili agli host, anche se le esigenze sono differenti:

- **Subnet 1:** 18 host
- **Subnet 2:** 28 host
- **Subnet 3:** 12 host
- **Subnet 4:** 8 host
- **Subnet 5:** 24 host
- **Subnet 6:** 16 host
- **Subnet 7:** 6 host
- **Subnet 8:** 22 host

Per ciascuna subnet determinare:

1. Indirizzo di rete
2. Subnet mask (notazione decimale e CIDR)
3. Indirizzo di broadcast
4. Intervallo degli indirizzi IP assegnabili agli host
5. Indirizzo IP del gateway (utilizzare il primo indirizzo assegnabile)

## Domande bonus

1. È possibile assegnare l'indirizzo IP `192.168.42.96` a un PC? Motivare la risposta.

2. Due PC hanno rispettivamente indirizzo IP `192.168.42.62` e `192.168.42.65`, entrambi con prefisso `/27`. Appartengono alla stessa subnet? Possono comunicare direttamente se collegati allo stesso switch?

3. Cosa accadrebbe se, sui due PC della domanda precedente, impostassimo una subnet mask `/24` anziché `/27`? 

4. Rimuovere il gateway predefinito dalla configurazione IP di un PC. È ancora possibile comunicare con gli altri PC della stessa subnet? Verificare sperimentalmente su PT e motivare la risposta.
