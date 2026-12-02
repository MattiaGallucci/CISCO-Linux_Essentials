---
tags: [command, linux, archivi]
aliases: []
date: 2026-11-03
---

# 🐧 zip

## 📖 Descrizione

Utility per l'archiviazione e la compressione di file nel formato standard `.zip`, ampiamente diffuso e compatibile con ambienti Microsoft Windows.

## 💻 Sintassi Base

```bash
zip [opzioni] archivio.zip <file/cartelle...>
```

## 🚩 Opzioni Principali

- `-r` → compressione ricorsiva (*recursive*); include le directory specificate e tutti i file e le sottocartelle in esse contenuti.

## 🚀 Utilizzi Pratici

- **Creare un archivio zip comprimendo file multipli tramite glob:**
  ```bash
  zip alpha_files.zip alpha*
  ```
- **Creare un archivio comprimendo ricorsivamente un'intera cartella:**
  ```bash
  zip -r School.zip School
  ```
- **Comprimere un singolo file preservando il file sorgente:**
  ```bash
  zip words.zip words
  ```
- **Comprimere ricorsivamente una directory di sistema:**
  ```bash
  zip -r udev.zip /etc/udev
  ```

## ⚠️ Note e Particolarità

A differenza di `gzip`, `bzip2` e `xz`, il comando `zip` non cancella i file originali non compressi, ma ne crea una copia compressa all'interno dell'archivio. Non necessita dell'opzione `-f` poiché richiede per convenzione il nome dell'archivio come primo argomento.

A differenza di `tar`, `zip` **non scende ricorsivamente all'interno delle sottodirectory** di default: se invocato su una cartella senza l'opzione `-r`, include unicamente la cartella vuota.

## 🔗 Argomenti Correlati

- [[unzip]] · [[tar]] · [[archiviazione-e-compressione]]

