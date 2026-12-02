---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-12-02
---

# 🐧 free

## 📖 Descrizione

Visualizza la quantità totale, usata e disponibile di memoria fisica (RAM) e di memoria virtuale (spazio di swap) del sistema.

## 💻 Sintassi Base

```bash
free [opzioni]
```

## 🚩 Opzioni Principali

- `-m` → mostra i valori arrotondati in megabyte.
- `-g` → mostra i valori arrotondati in gigabyte.
- `-s <secondi>` → aggiorna continuamente i dati della memoria ogni N secondi specificati.

## 🚀 Utilizzi Pratici

- **Controllare l'utilizzo di RAM e Swap in megabyte:**
  ```bash
  free -m
  ```
- **Controllare l'utilizzo di RAM e Swap in gigabyte:**
  ```bash
  free -g
  ```
- **Monitorare la memoria in tempo reale con aggiornamento ogni 10 secondi:**
  ```bash
  free -s 10
  ```

## ⚠️ Note e Particolarità

N/D

## 🔗 Argomenti Correlati

- [[hardware-e-architetture-cpu]] · [[gestione-memoria-e-swap]]
