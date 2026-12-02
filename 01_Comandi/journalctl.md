---
tags: [command, linux, pacchetti-sistema]
aliases: []
date: 2026-12-02
---

# 🐧 journalctl

## 📖 Descrizione

Strumento standard per consultare i log gestiti dal demone `systemd-journald` nei sistemi basati su systemd.

## 💻 Sintassi Base

```bash
journalctl
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Consultare i log di sistema gestiti da journald:**
  ```bash
  journalctl
  ```

## ⚠️ Note e Particolarità

I log di `journald` (in `/var/log/journal`) possono contenere sia dati testuali che binari; l'uso di `journalctl` è necessario perché leggerli direttamente con `cat` produrrebbe caratteri illeggibili o anomalie del terminale.

## 🔗 Argomenti Correlati

- [[dmesg]] · [[cat]] · [[less]] · [[file-di-log-e-rotazione]]
