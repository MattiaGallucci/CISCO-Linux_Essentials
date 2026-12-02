---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-12-02
---

# 🐧 dmesg

## 📖 Descrizione

Visualizza i messaggi prodotti dal kernel e dall'hardware attingendo direttamente al ring buffer (buffer circolare) del kernel.

## 💻 Sintassi Base

```bash
dmesg
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Filtrare in modo case-insensitive i messaggi del kernel relativi all'hardware USB:**
  ```bash
  dmesg | grep -i usb
  ```

## ⚠️ Note e Particolarità

Poiché può produrre un'enorme quantità di testo, è prassi standard filtrare l'output tramite pipe verso `less` o `grep`. Quando il ring buffer si riempie, i messaggi più vecchi vengono sovrascritti da quelli nuovi.

## 🔗 Argomenti Correlati

- [[grep]] · [[less]] · [[journalctl]] · [[file-di-log-e-rotazione]]
