---
tags: [concept, linux, rete]
date: 2026-10-28
---

# 📚 Servizi Server e di Rete

## 📖 Spiegazione

Linux è la piattaforma di riferimento per l'hosting di servizi server grazie alla stabilità, all'efficienza computazionale e all'approccio modulare, che permette di installare esclusivamente i componenti necessari riducendo la superficie di attacco e l'impiego di risorse.

## 🧩 Dettagli

### Principali Tipologie di Servizi Server

- **Server Web:**
  - Distribuiscono contenuti interpretati dai client via HTTP/HTTPS.
  - **Siti statici:** file restituiti esattamente come memorizzati sul disco.
  - **Siti dinamici:** richieste elaborate da backend applicativi (es. PHP, CMS) che generano i contenuti al volo.
  - Soluzioni diffuse: **Apache** (gestito in background dal demone/processo `httpd`) e **NGINX** (ottimizzato per elevate prestazioni su kernel moderni).
- **Server di Database (RDBMS):**
  - Strutturano, interrogano e archiviano i dati, tipicamente tramite linguaggio SQL.
  - Soluzioni diffuse: **MariaDB** (fork comunitario di MySQL), **PostgreSQL**, **Firebird**.
- **Server di Posta Elettronica:**
  - Architettura modulare composta da tre elementi distinti (a differenza delle suite monolitiche proprietarie):
    - **MTA (Mail Transfer Agent):** instrada e trasferisce i messaggi verso altri server (es. `Sendmail`, `Postfix`).
    - **MDA (Mail Delivery Agent):** invocato dall'ultimo MTA, archivia fisicamente il messaggio nella mailbox locale dell'utente.
    - **Server POP/IMAP:** permettono ai client locali di recuperare le email dal server remoto (es. `Dovecot`, `Cyrus IMAP`).
- **Servizi di Condivisione File:**
  - **Samba:** interoperabilità con ambienti Microsoft Windows (condivisioni SMB sia in veste di server che di client).
  - **Netatalk:** condivisione di file per client Apple Macintosh.
  - **NFS (Network File System):** protocollo nativo UNIX/Linux che opera a livello di kernel, consentendo di montare un filesystem remoto con trasparenza analoga a un disco locale.
- **Servizi di Rete e Directory:**
  - **DNS (Domain Name System):** traduce nomi di dominio in indirizzi IP numerici e memorizza record globali (es. server ISC tramite demone `bind`).
  - **LDAP (Lightweight Directory Access Protocol):** organizza ad albero credenziali e ruoli per l'autenticazione centralizzata (es. `OpenLDAP`).
  - **DHCP (Dynamic Host Configuration Protocol):** assegna automaticamente indirizzi IP ai client al momento dell'avvio via broadcast da un pool configurato (es. server `ISC DHCP`).

## 🔗 Comandi Correlati

- [[iptables]]

