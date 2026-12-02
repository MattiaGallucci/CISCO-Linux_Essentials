---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 ifdown

## 📖 Descrizione

Spegne una singola interfaccia di rete specifica senza riavviare l'intero servizio di rete del sistema.

## 💻 Sintassi Base

```bash
ifdown <interfaccia>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Disattivare l'interfaccia di rete `eth0`:**
  ```bash
  ifdown eth0
  ```

## ⚠️ Note e Particolarità

Insieme a `ifup`, rappresenta la best practice per applicare modifiche a una singola interfaccia evitando la caduta di tutte le connessioni del server.

## 🔗 Argomenti Correlati

- [[ifup]] · [[ifconfig]] · [[ip]] · [[configurazione-interfacce-di-rete]]
