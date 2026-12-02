---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 head

## 📖 Descrizione

Estrae e visualizza sullo standard output le prime righe di uno o più file di testo, oppure dell'input ricevuto tramite una pipeline (di default esattamente 10 righe).

## 💻 Sintassi Base

```bash
head [opzioni] [file]
```

## 🚩 Opzioni Principali

- `-n <num>` → specifica il numero di righe da visualizzare a partire dall'inizio del file.
- `-<num>` → forma contratta per definire il numero di righe da estrarre (es. `-5`, `-2`).
- `-n -<num>` → valore negativo; stampa l'intero file escludendo (tagliando via) le ultime N righe a partire dal fondo.

## 🚀 Utilizzi Pratici

- **Visualizzare le prime 10 righe predefinite di un file di configurazione:**
  ```bash
  head /etc/sysctl.conf
  ```
- **Visualizzare le prime 5 righe reindirizzandole in un nuovo file:**
  ```bash
  head -5 /etc/passwd > mypasswd
  ```
- **Visualizzare le prime 3 righe tramite la notazione estesa -n:**
  ```bash
  head -n 3 /etc/sysctl.conf
  ```
- **Stampare il documento escludendo le ultime 3 righe tramite valore negativo:**
  ```bash
  head -n -3 /etc/sysctl.conf
  ```
- **Stampare il file tagliando via le ultime 20 righe dal fondo:**
  ```bash
  head -n -20 /etc/passwd
  ```
- **Visualizzare le prime 2 righe di un file con notazione contratta:**
  ```bash
  head -2 /etc/passwd
  ```
- **Limitare ai primi 10 risultati l'output prolisso di ls tramite pipe:**
  ```bash
  ls /etc | head
  ```
- **Filtrare con grep le prime righe di un file passate tramite pipe:**
  ```bash
  head passwd | grep '[0-9]'
  ```
- **Leggere le prime 20 righe dei dettagli tecnici del processore:**
  ```bash
  head -n 20 /proc/cpuinfo
  ```

## ⚠️ Note e Particolarità

Di default stampa 10 righe. L'utilizzo di un valore negativo con `-n` è una funzionalità avanzata della versione GNU di `head` utile per rimuovere intestazioni o code senza dover calcolare preventivamente la lunghezza del file.

## 🔗 Argomenti Correlati

- [[tail]] · [[cat]] · [[less]] · [[more]] · [[reindirizzamento-e-pipeline]] · [[lscpu]] · [[hardware-e-architetture-cpu]]

