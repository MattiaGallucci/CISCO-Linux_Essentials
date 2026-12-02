---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-12-02
---

# 🐧 sysctl

## 📖 Descrizione

Permette di leggere e modificare in tempo reale i parametri del kernel in esecuzione esposti nella sottodirectory `/proc/sys`.

## 💻 Sintassi Base

```bash
sysctl [opzioni] [parametro]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

N/D

## ⚠️ Note e Particolarità

Le modifiche effettuate a caldo su `/proc/sys` sono temporanee; per renderle permanenti al riavvio è necessario configurare il file `/etc/sysctl.conf`. Non bisogna mai usare un editor di testo per aprire o modificare direttamente i file in `/proc/sys`.

## 🔗 Argomenti Correlati

- [[echo]] · [[cat]] · [[pseudo-filesystem-proc-e-sys]]
