---
tags: [concept, linux, permessi-utenti]
date: 2026-12-02
---

# 📚 Account Utenti, Gruppi e Privilegi

## 📖 Spiegazione

Gli account utente e i gruppi sono il fondamento della sicurezza in Linux: controllano l'accesso a file, directory e comandi. Le informazioni su utenti e gruppi sono salvate in file di testo dedicati sotto `/etc`.

## 🧩 Dettagli

### Tipologie di Account
- **`root` (UID 0):** Super-amministratore con controllo assoluto sul sistema. Si raccomanda di non usarlo per le attività quotidiane, elevando i privilegi solo temporaneamente tramite `su` o `sudo`.
- **Utenti standard (UID > 500 o 1000):** Account per persone fisiche.
- **Account di sistema (UID 1–499):** Usati dai demoni/servizi per isolamento e sicurezza; hanno spesso shell di non-login (`/usr/sbin/nologin`, `/bin/false`) e password bloccata (`*`) in `/etc/shadow`.

### File Database (`/etc/passwd`, `/etc/shadow`, `/etc/group`)
- **`/etc/passwd` (7 campi):** `nome:password(x):UID:GID:GECOS:home:shell` (documentato in `man 5 passwd`).
- **`/etc/shadow` (9 campi):** Contiene gli hash crittografici delle password e le politiche di scadenza (*password aging*: ultimo cambio in giorni dall'Epoch, minimo, massimo, avviso, inattività, scadenza account, riservato). Leggibile solo da `root` e gruppo `shadow`.
- **`/etc/group` (4 campi):** `nome_gruppo:password(x):GID:lista_utenti_secondari`. Ogni utente ha un gruppo primario (in `/etc/passwd`) e può appartenere a molti gruppi secondari.

### Monitoraggio Accessi (`utmp` vs `wtmp`)
- `/var/log/utmp` (letto da `who` e `w`): utenti *attualmente* connessi (`tty` per accessi locali, `pts` per terminali virtuali/remoti).
- `/var/log/wtmp` (letto da `last`): registro storico di tutti i login, logout e riavvii.

## 🔗 Comandi Correlati

- [[su]] · [[sudo]] · [[id]] · [[getent]] · [[who]] · [[w]] · [[last]] · [[man]] · [[grep]]
