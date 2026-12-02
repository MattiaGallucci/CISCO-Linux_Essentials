---
tags: [command, linux, disco-storage]
aliases: []
date: 2026-12-02
---

# 🐧 fdisk

## 📖 Descrizione

Strumento di amministrazione per gestire le tabelle delle partizioni dei dischi rigidi (creazione, formattazione ed eliminazione delle partizioni).

## 💻 Sintassi Base

```bash
fdisk [opzioni] [dispositivo]
```

## 🚩 Opzioni Principali

- `-l` → esegue il comando in modalità informativa, elencando la tabella delle partizioni dei dischi a blocchi rilevati senza apportare modifiche.

## 🚀 Utilizzi Pratici

- **Elencare in modo sicuro le partizioni di tutti i dischi rilevati:**
  ```bash
  fdisk -l
  ```
- **Visualizzare la geometria e le partizioni di un disco specifico:**
  ```bash
  fdisk -l /dev/sda
  ```

## ⚠️ Note e Particolarità

Richiede privilegi di amministratore (`root`). Nella modalità interattiva va usato con estrema cautela per evitare la perdita accidentale di dati. È associato principalmente allo standard di partizionamento MBR.

## 🔗 Argomenti Correlati

- [[ls]] · [[umount]] · [[dischi-partizioni-e-nomenclatura-dev]]
