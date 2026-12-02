---
tags: [command, linux, shell-scripting]
aliases: []
date: 2026-10-28
---

# 🐧 type

## 📖 Descrizione

Determina la natura e l'origine di un comando all'interno dell'ambiente di shell, distinguendo se si tratti di un comando interno (*shell builtin*), un eseguibile esterno su disco, un alias o una funzione.

## 💻 Sintassi Base

```bash
type [opzioni] <comando>
```

## 🚩 Opzioni Principali

- `-a` → visualizza esaustivamente tutte le istanze conosciute per il comando interrogato (sia definizioni interne che percorsi binari esterni o alias).

## 🚀 Utilizzi Pratici

- **Identificare un comando integrato direttamente nel codice della shell:**
  ```bash
  type cd
  ```
- **Localizzare la posizione di un comando esterno:**
  ```bash
  type cal
  ```
- **Verificare la natura di un comando che dispone sia di versione builtin sia di binario:**
  ```bash
  type echo
  ```
- **Visualizzare tutte le definizioni disponibili di un comando con l'opzione -a:**
  ```bash
  type -a echo
  ```
- **Identificare se un comando corrisponde a un alias e visualizzarne la mappatura:**
  ```bash
  type ll
  ```
- **Mostrare sia la mappatura dell'alias che il percorso del file eseguibile:**
  ```bash
  type -a ls
  ```
- **Localizzare un editor di testo o programma eseguibile standard:**
  ```bash
  type vi
  ```
- **Verificare la mancata disponibilità di un comando assente dal PATH:**
  ```bash
  type vlc
  ```
- **Verificare l'eventuale alias predefinito assegnato a un comando (es. opzione colore di ls):**
  ```bash
  type ls
  ```

## ⚠️ Note e Particolarità

A differenza di `which` (che si limita a scansionare i percorsi della variabile `PATH`), `type` riconosce e descrive accuratamente anche comandi interni (*builtin*), alias e funzioni di shell. Se un comando non risiede nel `PATH`, `type` restituisce l'errore "not found".

## 🔗 Argomenti Correlati

- [[which]] · [[alias]] · [[tipologie-di-comandi]] · [[ls]]

