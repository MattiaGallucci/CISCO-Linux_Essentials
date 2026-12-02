---
tags: [concept, linux, rete]
date: 2026-12-02
---

# 📚 Configurazione Interfacce di Rete

## 📖 Spiegazione

La configurazione di un'interfaccia di rete in Linux dipende dal tipo di connessione (**Wired** cablata o **Wireless**) e dalla modalità di assegnazione dell'indirizzo (**Statico**, tipico dei server, o **DHCP**, tipico dei client).

## 🧩 Dettagli

### File di Configurazione (Red Hat / CentOS)
- **`/etc/sysconfig/network-scripts/ifcfg-eth0`:** Contiene le impostazioni della singola interfaccia (`DEVICE`, `BOOTPROTO=none|dhcp`, `ONBOOT=yes`, `IPADDR`, `PREFIX`, `GATEWAY`, `DNS1`, `HWADDR`).
- **IPv6:** Gestito nello stesso file tramite direttive come `IPV6INIT=yes`, `IPV6ADDR`, `IPV6_DEFAULTGW` o `DHCPV6C=yes`, oltre all'abilitazione globale `NETWORKING_IPV6=yes` in `/etc/sysconfig/network`.

### Interfacce Principali
- **`eth0` (o `enp0s3`):** Scheda di rete Ethernet fisica o virtuale connessa alla rete esterna.
- **`lo` (Loopback):** Interfaccia virtuale speciale (`127.0.0.1` in IPv4, `::1` in IPv6) usata dal sistema per comunicare con se stesso (`localhost`).

## 🔗 Comandi Correlati

- [[ifconfig]] · [[ip]] · [[ifup]] · [[ifdown]] · [[service]]
