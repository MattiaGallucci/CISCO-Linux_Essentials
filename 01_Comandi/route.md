---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 route

## 📖 Descrizione

Visualizza la tabella di instradamento (routing table) del kernel, mostrando come vengono instradati i pacchetti verso le reti locali e il gateway predefinito (`default`).

## 💻 Sintassi Base

```bash
route [opzioni]
```

## 🚩 Opzioni Principali

- `-n` → visualizza gli indirizzi in formato puramente numerico (mostra `0.0.0.0` al posto di `default`) per evitare ritardi dovuti alla risoluzione dei nomi.

## 🚀 Utilizzi Pratici

- **Visualizzare la tabella di routing:**
  ```bash
  route
  ```
- **Visualizzare la tabella di routing in formato numerico:**
  ```bash
  route -n
  ```

## ⚠️ Note e Particolarità

In alcune distribuzioni moderne è considerato deprecato e sostituito da `ip route` (`ip route show`).

## 🔗 Argomenti Correlati

- [[ip]] · [[netstat]] · [[fondamenti-di-rete-e-ip]]
