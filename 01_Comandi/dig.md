---
tags: [command, linux, rete]
aliases: []
date: 2026-12-02
---

# 🐧 dig

## 📖 Descrizione

Esegue interrogazioni (query) dirette ai server DNS per verificare la risoluzione dei nomi a dominio e diagnosticare problemi DNS.

## 💻 Sintassi Base

```bash
dig [opzioni] <dominio | ip>
```

## 🚩 Opzioni Principali

- `-x <ip>` → esegue una risoluzione inversa (Reverse DNS lookup, record `PTR`) per trovare l'hostname associato a un indirizzo IP.

## 🚀 Utilizzi Pratici

- **Interrogare il DNS per ottenere l'indirizzo IP di un dominio:**
  ```bash
  dig example.com
  ```
- **Eseguire una risoluzione inversa da indirizzo IP a hostname:**
  ```bash
  dig -x 192.168.1.2
  ```

## ⚠️ Note e Particolarità

La sezione `ANSWER SECTION` dell'output riporta la risposta effettiva fornita dal server DNS.

## 🔗 Argomenti Correlati

- [[host]] · [[risoluzione-dei-nomi-e-dns]]
