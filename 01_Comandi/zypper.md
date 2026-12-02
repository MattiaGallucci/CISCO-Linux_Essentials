---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-10-28
---

# 🐧 zypper

## 📖 Descrizione

Gestore di pacchetti da riga di comando per il sistema ZYpp utilizzato nelle distribuzioni basate su RPM come openSUSE e SUSE Linux Enterprise. Consente di gestire l'installazione, la rimozione e l'aggiornamento del software risolvendo automaticamente le dipendenze.

## 💻 Sintassi Base

```bash
zypper [opzioni] <sottocomando> [argomenti]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Installare un pacchetto e le relative dipendenze tramite direttiva abbreviata:**
  ```bash
  zypper in nome-pacchetto
  ```

## ⚠️ Note e Particolarità

Sfrutta direttive abbreviate per i comandi (es. `in` per l'installazione contestuale di pacchetto e relative dipendenze). Le operazioni che alterano lo stato dei pacchetti (installazione, aggiornamento, rimozione) richiedono i privilegi dell'utente `root`, mentre agli utenti standard è consentita solo l'interrogazione e la ricerca.

## 🔗 Argomenti Correlati

- [[gestione-dei-pacchetti]] · [[rpm]]

