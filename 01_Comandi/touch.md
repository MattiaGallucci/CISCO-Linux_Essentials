---
tags: [command, linux, file-directory]
aliases: []
date: 2026-11-03
---

# 🐧 touch

## 📖 Descrizione

Genera nuovi file vuoti (con dimensione pari a 0 byte) utilizzabili come segnaposto, oppure aggiorna data e ora di accesso e modifica di file preesistenti.

## 💻 Sintassi Base

```bash
touch <file>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Creare un file vuoto di prova a 0 byte nella directory corrente:**
  ```bash
  touch sample
  ```
- **Creare simultaneamente più file vuoti:**
  ```bash
  touch sample.txt example.txt test.txt
  ```
- **Creare un file vuoto preliminare per operazioni di ridenominazione o test:**
  ```bash
  touch premove
  ```
- **Creare file vuoti in serie all'interno di un ciclo iterativo:**
  ```bash
  touch test$num
  ```

## ⚠️ Note e Particolarità

Se il file indicato come argomento non esiste, il comando lo crea istantaneamente privo di contenuto (0 byte). Se invece il file esiste già, `touch` non ne modifica né ne sovrascrive il contenuto, ma ne aggiorna i relativi timestamp.

## 🔗 Argomenti Correlati

- [[ls]] · [[cp]] · [[mv]] · [[rm]] · [[operazioni-su-file-e-directory]] · [[costrutti-condizionali-e-cicli]] · [[seq]]

