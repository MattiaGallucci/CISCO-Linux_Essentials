---
tags: [concept, linux, permessi-utenti]
date: 2026-12-02
---

# 📚 Gestione e Ciclo di Vita di Utenti e Gruppi

## 📖 Spiegazione

La creazione e la manutenzione di utenti e gruppi locali in Linux avvengono tramite strumenti dedicati (`useradd`, `usermod`, `userdel`, `groupadd`, `groupmod`, `groupdel`) che aggiornano in sicurezza i database di sistema e applicano le policy predefinite.

## 🧩 Dettagli

### User Private Group (UPG) vs Gruppo Condiviso
- **UPG (Red Hat, Debian/Ubuntu):** Alla creazione di un utente viene generato automaticamente un gruppo privato omonimo di cui l'utente è l'unico membro (UID e GID dovrebbero coincidere).
- **Gruppo primario condiviso:** I nuovi utenti vengono assegnati di default a un gruppo collettivo (es. `users`).

### File di Configurazione di `useradd`
- **`/etc/default/useradd`:** Controlla i default strutturali (`GROUP`, `HOME`, `INACTIVE`, `EXPIRE`, `SHELL`, `SKEL=/etc/skel`, `CREATE_MAIL_SPOOL`). La directory *Skeleton* (`/etc/skel`) funge da stampo i cui file nascosti vengono copiati nella nuova home.
- **`/etc/login.defs`:** Governa le politiche di sicurezza (`PASS_MAX_DAYS`, `PASS_MIN_DAYS`, `PASS_WARN_AGE`, `UID_MIN`/`UID_MAX`, `GID_MIN`/`GID_MAX`, `UMASK`, `ENCRYPT_METHOD` come SHA512).

### File Orfani e Policy Password
- **File Orfani:** File che perdono l'associazione a un utente o gruppo reale (es. dopo cambio UID/GID o eliminazione account/gruppo); individuabili con `find / -nogroup` o `find / -nouser`.
- **Policy Password:** Bilanciamento tra lunghezza, complessità e ciclo di vita (scadenza).

## 🔗 Comandi Correlati

- [[groupadd]] · [[groupmod]] · [[groupdel]] · [[useradd]] · [[usermod]] · [[userdel]] · [[passwd]] · [[chage]] · [[find]]
