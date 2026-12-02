---
tags: [command, linux, testo-pipe]
aliases: []
date: 2026-10-28
---

# 🐧 grep

## 📖 Descrizione

Scansiona l'input testuale ricevuto da file o da una pipeline filtrando e visualizzando a video le righe che corrispondono al pattern indicato.

## 💻 Sintassi Base

```bash
grep [opzioni] <pattern> [file]
```

## 🚩 Opzioni Principali

- `-c` → conta e restituisce unicamente il numero di righe che corrispondono al pattern (*count*).
- `-n` → visualizza il numero di riga originale del file prima di ogni corrispondenza (*number*).
- `-v` → inverte la corrispondenza (*invert match*), visualizzando solo le righe che non contengono il pattern.
- `-i` → ricerca insensibile a maiuscole e minuscole (*ignore case* / case-insensitive).
- `-w` → ricerca a parola intera (*word match*), evitando corrispondenze parziali all'interno di altre parole.
- `-E` → abilita il supporto per le Espressioni Regolari Estese (*Extended Regular Expressions*, ERE).
- `--color` → evidenzia visivamente a colori la corrispondenza testuale nella riga.
- `-q` → modalità silenziosa (*quiet*); non scrive nulla sullo standard output e termina con codice 0 non appena trova una corrispondenza.

## 🚀 Utilizzi Pratici

- **Filtrare l'output delle variabili d'ambiente per individuare una variabile specifica:**
  ```bash
  env | grep variable1
  ```
- **Verificare la presenza di una seconda variabile all'interno dell'ambiente:**
  ```bash
  env | grep variable2
  ```
- **Cercare e stampare le righe contenenti una stringa specifica in un file:**
  ```bash
  grep bash /etc/passwd
  ```
- **Evidenziare a colori il termine cercato nel testo tramite opzione dedicata:**
  ```bash
  grep --color bash /etc/passwd
  ```
- **Contare il numero di righe contenenti il pattern senza stamparle:**
  ```bash
  grep -c bash /etc/passwd
  ```
- **Stampare il numero di riga originale accanto a ciascuna corrispondenza trovata:**
  ```bash
  grep -n bash /etc/passwd
  ```
- **Filtrare in modo inverso escludendo tutte le righe contenenti una parola specifica:**
  ```bash
  grep -v nologin /etc/passwd
  ```
- **Eseguire una ricerca case-insensitive ignorando maiuscole e minuscole:**
  ```bash
  grep -i the newhome.txt
  ```
- **Cercare corrispondenze esclusivamente a parola intera:**
  ```bash
  grep -w are newhome.txt
  ```
- **Ricercare pattern con il carattere punto per sostituire singoli caratteri qualsiasi:**
  ```bash
  grep 'r..f' red.txt
  grep 'r..t' /etc/passwd
  grep '....' red.txt
  grep '.y' passwd
  ```
- **Filtrare righe che contengono caratteri compresi in un intervallo tra parentesi quadre:**
  ```bash
  grep '[0-9]' profile.txt
  head passwd | grep '[0-9]'
  ```
- **Filtrare righe contenenti caratteri non compresi nell'intervallo specificato (negazione):**
  ```bash
  grep '[^0-9]' profile.txt
  ```
- **Cercare zero o più occorrenze del carattere precedente tramite asterisco:**
  ```bash
  grep 're*d' red.txt
  grep 'r[oe]*d' red.txt
  grep 'z*' red.txt
  grep 'ee*' red.txt
  ```
- **Ancorare la ricerca all'inizio della riga tramite accento circonflesso (^):**
  ```bash
  grep '^root' /etc/passwd
  ```
- **Ancorare la ricerca alla fine della riga tramite simbolo del dollaro ($):**
  ```bash
  grep 'r$' alpha-first.txt
  grep 'sync$' passwd
  ```
- **Disabilitare il significato speciale di un metacarattere regex tramite escape con backslash:**
  ```bash
  grep 're\*' newhome.txt
  ```
- **Utilizzare espressioni regolari estese per rendere opzionale un carattere (?):**
  ```bash
  grep -E 'colou?r' spelling.txt
  ```
- **Utilizzare espressioni regolari estese per imporre una o più occorrenze (+):**
  ```bash
  grep -E 'e+' red.txt
  ```
- **Cercare pattern alternativi con l'operatore logico OR (|) in modalità estesa:**
  ```bash
  grep -E 'gray|grey' spelling.txt
  grep -E 'sshd|root|operator' passwd
  ```
- **Cercare sequenze ripetute di caratteri con quantificatore numerico tra graffe in modalità estesa:**
  ```bash
  grep -E '[0-9]{3}' passwd
  ```
- **Verificare la presenza di una stringa in modalità silenziosa all'interno di una condizione if:**
  ```bash
  if grep -q root /etc/passwd; then echo "root is in the password file"; fi
  ```
- **Cercare una variabile all'interno di un file di sistema silenziando l'output su /dev/null per valutarne l'exit status:**
  ```bash
  if grep $name /etc/passwd > /dev/null; then echo "$name is on this system"; fi
  ```

## ⚠️ Note e Particolarità

Negli ambienti Linux standard viene frequentemente associato a un alias predefinito (`alias grep='grep --color=auto'`) per evidenziare cromaticamente le corrispondenze trovate.

## 🔗 Argomenti Correlati

- [[env]] · [[echo]] · [[variabili-di-shell-e-ambiente]] · [[egrep]] · [[espressioni-regolari]] · [[reindirizzamento-e-pipeline]] · [[costrutti-condizionali-e-cicli]] · [[scripting-di-shell]]

