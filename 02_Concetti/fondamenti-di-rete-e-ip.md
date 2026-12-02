---
tags: [concept, linux, rete]
date: 2026-12-02
---

# 📚 Fondamenti di Rete e Indirizzamento IP

## 📖 Spiegazione

La comunicazione in rete si basa su dispositivi interconnessi (**host**), apparati di instradamento (**router/gateway**) e suite di protocolli standard (**TCP/IP**) che suddividono i dati in **pacchetti** indirizzati tramite **indirizzi IP** e **porte**.

## 🧩 Dettagli

### Terminologia Essenziale
- **Host / Client / Server:** Un *host* è qualsiasi dispositivo in rete; un *server* eroga un servizio, un *client* vi accede.
- **Router (Gateway):** Apparato che collega reti diverse instradando le comunicazioni tra di esse.
- **Subnet Mask:** Sistema numerico che definisce quali indirizzi IP appartengono alla stessa rete locale.
- **DHCP:** Protocollo che assegna dinamicamente e automaticamente IP, subnet mask e configurazioni ai client.
- **Porte di rete:** Numeri univoci associati a specifici servizi (es. porta `22` per SSH). Una porta in stato `LISTEN` indica un servizio in ascolto.

### IPv4 vs IPv6 e NAT
- **IPv4:** Indirizzi a 32 bit divisi in 4 ottetti decimali da 0 a 255 (es. `192.168.10.120`), con limite di circa 4,3 miliardi di indirizzi.
- **IPv6:** Indirizzi a 128 bit in formato esadecimale (es. `2001:0db8:85a3:0042:1000:8a2e:0370:7334`), con spazio praticamente inesauribile e instradamento più efficiente.
- **NAT (Network Address Translation):** Permette a un'intera rete privata di accedere a Internet presentandosi con un solo indirizzo IP pubblico (quello del router), mitigando l'esaurimento degli indirizzi IPv4.

## 🔗 Comandi Correlati

- [[ifconfig]] · [[ip]] · [[route]] · [[ping]] · [[netstat]] · [[ss]]
