---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-10-28
---

# 🐧 dpkg

## 📖 Descrizione

Comando di basso livello (back-end) per la gestione diretta dei singoli file di pacchetto locali in formato `.deb` sui sistemi Debian e distribuzioni derivate.

## 💻 Sintassi Base

```bash
dpkg [opzioni] <file.deb>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

N/D

## ⚠️ Note e Particolarità

Opera a basso livello interagendo unicamente con i file di pacchetto locali, senza risolvere automaticamente le dipendenze da repository remoti (compito demandato a front-end quali `apt-get` o `aptitude`). Le operazioni che alterano lo stato dei pacchetti richiedono i privilegi di `root`.

## 🔗 Argomenti Correlati

- [[gestione-dei-pacchetti]] · [[apt-get]]

