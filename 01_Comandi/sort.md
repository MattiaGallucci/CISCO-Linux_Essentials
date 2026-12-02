---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 sort

## 📖 Descrizione

Riorganizza le righe di un file di testo o del flusso ricevuto da una pipeline, ordinandole alfabeticamente o numericamente in base all'intera riga o a colonne (campi) specifiche.

## 💻 Sintassi Base

```bash
sort [opzioni] [file]
```

## 🚩 Opzioni Principali

- `-t <delim>` → imposta il carattere delimitatore dei campi (es. `-t:` per i due punti, `-t,` per la virgola).
- `-k <num>` → specifica il numero della colonna (campo) da utilizzare come chiave di ordinamento (es. `-k3`, `-k2`).
- `-n` → impone l'ordinamento numerico anziché alfabetico/stringa (può essere applicato anche direttamente a un campo, es. `-k1n`).
- `-r` → inverte l'ordine dei risultati (*reverse*, decrescente).

## 🚀 Utilizzi Pratici

- **Ordinare alfabeticamente l'intero file considerando ogni riga come stringa:**
  ```bash
  sort mypasswd
  ```
- **Ordinare numericamente in base al terzo campo delimitato da due punti:**
  ```bash
  sort -t: -n -k3 mypasswd
  ```
- **Ordinare numericamente in ordine decrescente in base al terzo campo:**
  ```bash
  sort -t: -n -r -k3 mypasswd
  ```
- **Eseguire un ordinamento multi-livello su file CSV specificando colonne e tipi differenti:**
  ```bash
  sort -t, -k2 -k1n -k3 os.csv
  ```
- **Ordinare alfabeticamente le colonne estratte da cut all'interno di una pipeline:**
  ```bash
  cut -d: -f1 /etc/passwd | sort | more
  ```

## ⚠️ Note e Particolarità

Se non specificato, il delimitatore predefinito tra le colonne è lo spazio vuoto o la tabulazione. Senza il flag `-n`, i numeri vengono trattati come caratteri testuali (es. "10" viene prima di "2").

## 🔗 Argomenti Correlati

- [[cut]] · [[wc]] · [[more]] · [[reindirizzamento-e-pipeline]]

