---
tags: [command, linux, permessi-utenti]
aliases: []
date: 2026-12-02
---

# 🐧 chgrp

## 📖 Descrizione

Trasferisce la proprietà di gruppo di un file o di una directory esistente a un altro gruppo.

## 💻 Sintassi Base

```bash
chgrp [opzioni] <gruppo> <file_o_directory>
```

## 🚩 Opzioni Principali

- `-R` → applica il cambio di gruppo ricorsivamente alla directory e a tutto il suo contenuto.

## 🚀 Utilizzi Pratici

- **Cambiare il gruppo proprietario di un file:**
  ```bash
  chgrp research sample
  ```
- **Cambiare ricorsivamente il gruppo di una directory e del suo contenuto:**
  ```bash
  chgrp -R development test_dir
  ```

## ⚠️ Note e Particolarità

Un utente standard può usare `chgrp` solo sui file che possiede e può trasferirli unicamente a un gruppo di cui è già membro. L'utente `root` può assegnare qualsiasi file a qualsiasi gruppo.

## 🔗 Argomenti Correlati

- [[chown]] · [[newgrp]] · [[groups]] · [[permessi-e-proprieta-file]]
