---
tags: [command, linux, archivi]
aliases: []
date: 2026-11-03
---

# 🐧 gunzip

## 📖 Descrizione

Utility per la decompressione di file compressi con `gzip` (`.gz`), equivalente all'invocazione di `gzip -d`.

## 💻 Sintassi Base

```bash
gunzip [opzioni] <file.gz>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Ripristinare il file originale rimuovendo la variante compressa:**
  ```bash
  gunzip longfile.txt.gz
  ```
- **Decomprimere un file ripristinando i dati originali:**
  ```bash
  gunzip words.gz
  ```

## ⚠️ Note e Particolarità

Durante l'estrazione, `gunzip` ripristina il file allo stato originale ed elimina contestualmente l'archivio compresso `.gz`.

## 🔗 Argomenti Correlati

- [[gzip]] · [[tar]] · [[archiviazione-e-compressione]]

