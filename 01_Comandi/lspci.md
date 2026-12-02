---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-12-02
---

# 🐧 lspci

## 📖 Descrizione

Elenca tutti i dispositivi e le periferiche collegate al bus PCI della scheda madre (come schede video, controller di rete e controller di archiviazione).

## 💻 Sintassi Base

```bash
lspci [opzioni]
```

## 🚩 Opzioni Principali

- `-k` → espande l'output mostrando, oltre al nome del dispositivo, il driver o modulo del kernel attualmente in uso.

## 🚀 Utilizzi Pratici

- **Visualizzare l'elenco delle periferiche PCI collegate al sistema:**
  ```bash
  lspci
  ```
- **Ispezionare i dispositivi PCI insieme ai relativi driver del kernel caricati:**
  ```bash
  lspci -k
  ```

## ⚠️ Note e Particolarità

Utile per identificare rapidamente hardware non riconosciuto o privo di driver.

## 🔗 Argomenti Correlati

- [[lsusb]] · [[lsmod]] · [[hardware-e-architetture-cpu]]
