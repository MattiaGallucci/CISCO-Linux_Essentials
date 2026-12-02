---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 newgrp

## 📖 Descrizione

Cambia temporaneamente il gruppo primario dell'utente corrente (scegliendo tra i propri gruppi secondari) avviando una nuova sub-shell, in modo che i nuovi file creati ereditino quel gruppo proprietario.

## 💻 Sintassi Base

```bash
newgrp <nome_gruppo>
```

## 🚩 Opzioni Principali

N/D

## 🚀 Utilizzi Pratici

- **Impostare temporaneamente `research` come gruppo primario:**
  ```bash
  newgrp research
  ```

## ⚠️ Note e Particolarità

Poiché `newgrp` avvia una nuova shell, per ripristinare il gruppo primario originale è sufficiente chiuderla digitando `exit`.

## 🔗 Argomenti Correlati

- [[groups]] · [[id]] · [[exit]] · [[chgrp]] · [[permessi-e-proprieta-file]]
