---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 tail

## 📖 Descrizione

Estrae e visualizza sullo standard output le ultime righe di uno o più file di testo, oppure dell'input proveniente da una pipeline (di default esattamente 10 righe).

## 💻 Sintassi Base

```bash
tail [opzioni] [file]
```

## 🚩 Opzioni Principali

- `-n <num>` → specifica il numero di righe da estrarre a partire dalla fine del file.
- `-<num>` → notazione contratta per definire il numero di righe finali da visualizzare (es. `-5`).
- `-n +<num>` → valore positivo preceduto dal segno più; ignora le righe iniziali e inizia a stampare a partire dalla riga N indicata fino alla fine del documento.
- `-f` → modalità *follow*; mantiene il file aperto e stampa a video le nuove righe in tempo reale man mano che vengono aggiunte.

## 🚀 Utilizzi Pratici

- **Visualizzare le ultime 10 righe predefinite di un file di sistema:**
  ```bash
  tail /etc/passwd
  ```
- **Visualizzare le ultime 5 righe di un file tramite notazione contratta:**
  ```bash
  tail -5 /etc/sysctl.conf
  ```
- **Stampare il contenuto di un file a partire da una riga specifica fino alla fine:**
  ```bash
  nl /etc/passwd | tail -n +25
  ```
- **Estrarre le ultime 5 righe dell'output di ls tramite pipe:**
  ```bash
  ls /etc | tail -5
  ```
- **Estrarre le ultime 5 righe numerate preservando la numerazione originaria:**
  ```bash
  ls /etc/ssh | nl | tail -5
  ```
- **Estrarre le ultime 5 righe prima di applicare la numerazione:**
  ```bash
  ls /etc/ssh | tail -5 | nl
  ```
- **Monitorare in tempo reale i file di log man mano che vengono scritti (follow):**
  ```bash
  tail -f
  ```

## ⚠️ Note e Particolarità

Di default stampa esattamente 10 righe. L'opzione `-f` è uno strumento fondamentale per gli amministratori di sistema per il monitoraggio e il debug diagnostico dei file di log in tempo reale.

## 🔗 Argomenti Correlati

- [[head]] · [[cat]] · [[nl]] · [[reindirizzamento-e-pipeline]]

