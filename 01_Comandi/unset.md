---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 unset

## 📖 Descrizione

Rimuove una variabile dalla memoria della sessione shell o dall'ambiente globale di sistema, eliminandone la definizione.

## 💻 Sintassi Base

```bash
unset <nome-variabile>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Rimuovere una variabile d'ambiente o locale precedentemente allocata:**
  ```bash
  unset variable2
  ```

## ⚠️ Note e Particolarità

Dopo l'esecuzione di `unset`, la variabile non è più definita e non viene più elencata da `env` né espansa con `$`.

## 🔗 Argomenti Correlati

- [[export]] · [[env]] · [[variabili-di-shell-e-ambiente]]

