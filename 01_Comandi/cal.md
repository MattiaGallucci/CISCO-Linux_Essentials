---
tags: [command, linux, altro]
aliases: []
date: 2026-10-28
---

# 🐧 cal

## 📖 Descrizione

Visualizza a video un calendario testuale formattato per un mese e anno specificati o per l'intera annualità indicata come argomento.

## 💻 Sintassi Base

```bash
cal [mese] [anno]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Visualizzare il calendario per un mese specifico di un determinato anno:**
  ```bash
  cal 5 2030
  ```
- **Visualizzare tutti i mesi dell'anno indicato come singolo argomento:**
  ```bash
  cal 2019
  ```
- **Concatenare la stampa di mesi consecutivi mediante punto e virgola:**
  ```bash
  cal 1 2030; cal 2 2030; cal 3 2030
  ```
- **Visualizzare il calendario del mese corrente:**
  ```bash
  cal
  ```

## ⚠️ Note e Particolarità

I parametri posizionali accettano il mese espresso in formato numerico (es. `5` per maggio) seguito dall'anno a quattro cifre. Se invocato con un solo argomento numerico a quattro cifre, genera la visualizzazione dell'intero anno. Se invocato senza argomenti, mostra il calendario del mese e anno in corso.

## 🔗 Argomenti Correlati

- [[date]] · [[operatori-di-controllo]] · [[alias]] · [[scripting-di-shell]]

