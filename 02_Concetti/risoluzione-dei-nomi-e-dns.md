---
tags: [concept, linux, rete]
date: 2026-12-02
---

# 📚 Risoluzione dei Nomi e DNS

## 📖 Spiegazione

La risoluzione dei nomi (*Name Resolution*) traduce i nomi host mnemonici (es. `www.example.com`) negli indirizzi IP numerici necessari alle macchine per comunicare.

## 🧩 Dettagli

### I Tre File Fondamentali
1. **`/etc/hosts`:** Tabella locale gestita manualmente che associa staticamente nomi host a indirizzi IP (es. `127.0.0.1 localhost`).
2. **`/etc/resolv.conf`:** Contiene l'elenco degli indirizzi IP dei server DNS (`nameserver`) da interrogare. Se ce ne sono più di uno, funge da fallback in caso di timeout.
3. **`/etc/nsswitch.conf`:** *Name Service Switch*; stabilisce l'ordine di priorità con cui il sistema cerca i nomi tramite la direttiva `hosts:`.

### Ordine di Priorità (`hosts: files dns`)
- **Priorità 1 (`files`):** Consulta `/etc/hosts`. Se trova una corrispondenza, la risoluzione termina subito senza failover.
- **Priorità 2 (`dns`):** Se non trova nulla in locale, interroga i server DNS elencati in `/etc/resolv.conf`.

### Principali Record DNS
- **A:** Associa un nome a dominio a un indirizzo IPv4.
- **PTR:** Usato per la risoluzione inversa (da indirizzo IP a nome host).
- **CNAME:** *Canonical Name*, definisce un alias per un altro nome a dominio.
- **SOA:** *Start of Authority*, indica il server primario e autorevole per il dominio.

## 🔗 Comandi Correlati

- [[dig]] · [[host]] · [[ping]] · [[cat]] · [[grep]]
