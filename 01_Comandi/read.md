---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-11-08
---

# 🐧 read

## 📖 Descrizione

Legge una riga dallo standard input o dalla tastiera dell'utente e ne assegna il contenuto a una o più variabili di shell.

## 💻 Sintassi Base

```bash
read <variabile>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Acquisire un input testuale dall'utente e salvarlo in una variabile:**
  ```bash
  read NAME
  ```
- **Chiedere un valore interattivo preceduto da prompt con echo:**
  ```bash
  echo -n "What is your name? "
  read NAME
  ```
- **Acquisire un dato numerico da valutare in uno script condizionale:**
  ```bash
  read age
  ```
- **Acquisire un input da verificare ciclicamente all'interno di un ciclo while:**
  ```bash
  read num
  ```

## ⚠️ Note e Particolarità

Sospende l'esecuzione dello script fino alla pressione del tasto Invio da parte dell'utente. È ampiamente utilizzato negli script interattivi per raccogliere parametri a tempo di esecuzione invece di richiederli unicamente come argomenti da riga di comando.

## 🔗 Argomenti Correlati

- [[echo]] · [[variabili-di-shell-e-ambiente]] · [[scripting-di-shell]] · [[costrutti-condizionali-e-cicli]]

