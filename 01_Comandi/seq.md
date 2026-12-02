---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-11-08
---

# 🐧 seq

## 📖 Descrizione

Stampa una sequenza crescente o decrescente di numeri interi, spesso impiegata negli script per alimentare cicli iterativi e generare elenchi numerici sequenziali.

## 💻 Sintassi Base

```bash
seq <inizio> <fine>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Generare a video una sequenza numerica da 1 a 12:**
  ```bash
  seq 1 12
  ```
- **Generare una sequenza di numeri all'interno di un ciclo for per creare file numerati:**
  ```bash
  for num in `seq 1 12`; do touch test$num; done
  ```

## ⚠️ Note e Particolarità

Negli script di shell e nei cicli `for`, il comando `seq` viene tipicamente racchiuso tra backtick `` `seq 1 12` `` o all'interno di `$(seq 1 12)` per convertire la sequenza stampata in una lista di argomenti su cui iterare.

## 🔗 Argomenti Correlati

- [[touch]] · [[costrutti-condizionali-e-cicli]] · [[scripting-di-shell]]

