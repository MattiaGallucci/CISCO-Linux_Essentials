---
tags: [command, linux, archivi]
aliases: []
date: 2026-11-03
---

# 🐧 bunzip2

## 📖 Descrizione

Utility per la decompressione e il ripristino di file e archivi precedentemente compressi tramite `bzip2`.

## 💻 Sintassi Base

```bash
bunzip2 [opzioni] <file.bz2>
```

## 🚩 Opzioni Principali

- `-c` → invia l'output decompresso sullo standard output (a video o verso una pipe) preservando il file compresso su disco.

## 🚀 Utilizzi Pratici

- **Decomprimere un file ripristinando il file originale:**
  ```bash
  bunzip2 words.bz2
  ```
- **Inviare l'output decompresso sullo standard output intercettato da tar in pipeline:**
  ```bash
  bunzip2 -c folders.tbz | tar -t
  ```

## ⚠️ Note e Particolarità

Di default decomprime ed elimina l'archivio compresso `.bz2` ripristinando il file originale; specificando l'opzione `-c`, i dati vengono invece trasmessi sullo standard output lasciando inalterato il file su disco.

## 🔗 Argomenti Correlati

- [[bzip2]] · [[tar]] · [[archiviazione-e-compressione]]

