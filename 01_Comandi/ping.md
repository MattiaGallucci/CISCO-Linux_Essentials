---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 ping

## 📖 Descrizione

Invia pacchetti ICMP echo request a un host di rete per verificarne la raggiungibilità e i tempi di risposta.

## 💻 Sintassi Base

```bash
ping [opzioni] <destinazione>
```

## 🚩 Opzioni Principali

- `-c<num>` → invia un numero specifico di pacchetti ICMP (es. `-c1`) invece di continuare all'infinito.

## 🚀 Utilizzi Pratici

- **Inviare un singolo pacchetto ICMP a localhost:**
  ```bash
  ping -c1 localhost
  ```
- **Eseguire ping in foreground scartando l'output:**
  ```bash
  ping localhost > /dev/null
  ```
- **Eseguire ping in background scartando l'output:**
  ```bash
  ping localhost > /dev/null &
  ```

## ⚠️ Note e Particolarità

In Linux, se non viene specificato un limite con `-c`, `ping` continua l'esecuzione all'infinito finché non viene interrotto (es. con `Ctrl+C` o `kill`).

## 🔗 Argomenti Correlati

- [[jobs]] · [[kill]] · [[killall]] · [[processi-e-multitasking]]
