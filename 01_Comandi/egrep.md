---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-11-08
---

# 🐧 egrep

## 📖 Descrizione

Variante del comando grep che abilita nativamente le Espressioni Regolari Estese (ERE) per la ricerca di pattern complessi all'interno di file o flussi di testo.

## 💻 Sintassi Base

```bash
egrep [opzioni] <pattern> [file]
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Cercare pattern estesi con alternanza OR e raggruppamento tra parentesi tonde:**
  ```bash
  egrep 'no(b|n)' passwd
  ```

## ⚠️ Note e Particolarità

Negli ambienti Linux moderni `egrep` è considerato deprecato ed è funzionalmente equivalente all'esecuzione di `grep -E`.

## 🔗 Argomenti Correlati

- [[grep]] · [[espressioni-regolari]]

