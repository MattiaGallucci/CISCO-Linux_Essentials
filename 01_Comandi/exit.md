---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-11-08
---

# 🐧 exit

## 📖 Descrizione

Termina la sessione corrente della shell o interrompe l'esecuzione di uno script, restituendo al sistema operativo un codice di uscita (exit code) specificato.

## 💻 Sintassi Base

```bash
exit [n]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Terminare uno script restituendo un codice di uscita numerico personalizzato:**
  ```bash
  exit 0
  ```
- **Terminare uno script segnalando uno stato di errore (valore tra 1 e 255):**
  ```bash
  exit 1
  ```

## ⚠️ Note e Particolarità

Il parametro numerico `n` specifica il codice d'uscita (exit status) catturato dalla variabile speciale `$?`. Il valore `0` indica terminazione con successo, mentre qualsiasi valore compreso tra 1 e 255 indica un codice di errore specifico. Se omesso, viene restituito il codice di uscita dell'ultimo comando eseguito prima di `exit`.

## 🔗 Argomenti Correlati

- [[variabili-di-shell-e-ambiente]] · [[scripting-di-shell]] · [[costrutti-condizionali-e-cicli]]

