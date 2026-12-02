---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 ip

## 📖 Descrizione

Strumento moderno e universale per la configurazione e il controllo del networking di sistema, che sostituisce comandi legacy come `ifconfig` e `route`.

## 💻 Sintassi Base

```bash
ip [opzioni] <oggetto> <comando>
```

## 🚩 Opzioni Principali

- `addr show` → visualizza gli indirizzi IP, MAC e le informazioni di tutte le interfacce.
- `route` (o `route show`) → visualizza la tabella di routing del kernel.
- `-s link` → visualizza le statistiche delle interfacce di rete (sostituto di `netstat -i`).
- `maddr` → visualizza gli indirizzi multicast (sostituto di `netstat -g`).

## 🚀 Utilizzi Pratici

- **Visualizzare le informazioni di tutte le interfacce di rete:**
  ```bash
  ip addr show
  ```
- **Visualizzare la tabella di routing:**
  ```bash
  ip route show
  ```

## ⚠️ Note e Particolarità

N/D

## 🔗 Argomenti Correlati

- [[ifconfig]] · [[route]] · [[netstat]] · [[ss]] · [[configurazione-interfacce-di-rete]]
