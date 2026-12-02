---
tags: [command, linux, archivi]
aliases: []
date: 2026-11-03
---

# 🐧 unzip

## 📖 Descrizione

Utility per elencare, ispezionare ed estrarre file e cartelle da archivi compressi in formato `.zip`.

## 💻 Sintassi Base

```bash
unzip [opzioni] archivio.zip [file...]
```

## 🚩 Opzioni Principali

- `-l` → elenca (*list*) il contenuto dettagliato dell'archivio zip (dimensione, data, ora e nome file) senza estrarlo su disco.

## 🚀 Utilizzi Pratici

- **Visualizzare l'elenco dei file presenti nell'archivio senza estrarli:**
  ```bash
  unzip -l School.zip
  ```
- **Estrarre l'intero archivio zip nella directory corrente:**
  ```bash
  unzip School.zip
  ```
- **Estrarre un singolo file fornendo il suo percorso interno esatto:**
  ```bash
  unzip School.zip School/Math/numbers.txt
  ```
- **Estrarre selettivamente file corrispondenti a un pattern glob:**
  ```bash
  unzip School.zip School/Art/*t
  ```
- **Visualizzare le informazioni dettagliate di un archivio compresso:**
  ```bash
  unzip -l udev.zip
  ```
- **Estrarre un archivio compresso sovrascrivendo o creando la gerarchia locale:**
  ```bash
  unzip udev.zip
  ```

## ⚠️ Note e Particolarità

Se nella directory di destinazione sono già presenti file con lo stesso nome, `unzip` entra in modalità interattiva chiedendo all'utente se desidera sovrascriverli (`[y]es, [n]o, [A]ll, [N]one, [r]ename`). Per estrazioni pulite è consigliabile estrarre l'archivio all'interno di una cartella dedicata.

L'estrazione mirata di un singolo file richiede l'intero percorso interno relativo memorizzato nell'archivio: specificare il solo nome base del file (basename) genera un errore di mancata corrispondenza (`caution: filename not matched`). Supporta nativamente caratteri globbing per estrazioni parziali.

## 🔗 Argomenti Correlati

- [[zip]] · [[tar]] · [[archiviazione-e-compressione]]

