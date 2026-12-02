---
tags: [command, linux, archivi]
aliases: []
date: 2026-11-03
---

# 🐧 gzip

## 📖 Descrizione

Strumento standard nei sistemi Linux per la compressione di file singoli tramite algoritmo senza perdita (lossless) Lempel-Ziv.

## 💻 Sintassi Base

```bash
gzip [opzioni] <file>
```

## 🚩 Opzioni Principali

- `-l` → visualizza le statistiche di compressione del file compresso (dimensione compressa, non compressa, rapporto percentuale e nome originale).
- `-d` → decomprime il file ripristinandolo allo stato originale (equivalente al comando `gunzip`).

## 🚀 Utilizzi Pratici

- **Comprimere un file di testo:**
  ```bash
  gzip longfile.txt
  ```
- **Visualizzare le statistiche di compressione di un file compresso:**
  ```bash
  gzip -l longfile.txt.gz
  ```
- **Comprimere un file di grandi dimensioni:**
  ```bash
  gzip words
  ```
- **Visualizzare le statistiche di compressione di un archivio tar compresso:**
  ```bash
  gzip -l alpha_files.tar.gz
  ```

## ⚠️ Note e Particolarità

Invocando il comando su un file, `gzip` aggiunge l'estensione `.gz` e cancella automaticamente il file originale non compresso, sostituendolo con la variante compressa. Comprimere un file già compresso (come un'immagine JPEG o un archivio `.gz`) non ne riduce ulteriormente le dimensioni.

## 🔗 Argomenti Correlati

- [[gunzip]] · [[tar]] · [[bzip2]] · [[xz]] · [[archiviazione-e-compressione]]

