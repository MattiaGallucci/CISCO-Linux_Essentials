---
tags: [concept, linux, shell-scripting]
date: 2026-11-08
---

# 📚 Costrutti Condizionali e Cicli

## 📖 Spiegazione

I costrutti condizionali e i cicli consentono di controllare il flusso di esecuzione all'interno degli script di shell, implementando logiche decisionali in base all'esito dei comandi o iterazioni ripetute su insiemi di dati e condizioni di stato.

## 🧩 Dettagli

### Costrutti Condizionali (Branching)

#### Struttura if / elif / else
Valuta l'exit code di un comando o di un test: se restituisce `0` (successo), esegue il blocco `then`; in caso contrario, valuta eventuali clausole `elif` o esegue il ramo alternativo `else`. Il costrutto termina obbligatoriamente con la parola chiave `fi`.
```bash
if comando; then
    # istruzioni se il codice di uscita è 0
elif [ condizione ]; then
    # istruzioni se il ramo elif è vero
else
    # istruzioni in caso di fallimento
fi
```
Può valutare comandi standard (es. `grep -q pattern file` o reindirizzando su `/dev/null`) oppure test logici ed aritmetici tramite `test` o parentesi quadre.

#### Il comando test e le parentesi quadre `[ ]`
La sintassi con le parentesi quadre `[ ]` costituisce l'alias standard del comando `test`. Richiede tassativamente uno spazio dopo la parentesi aperta e prima di quella chiusa.

| Tipo di Test | Operatore / Sintassi | Condizione Verificata (Vera se restituisce 0) |
| :--- | :--- | :--- |
| **File system** | `[ -f /path/file ]` | Il percorso esiste ed è un file regolare |
| | `[ -d /path/dir ]` | Il percorso esiste ed è una directory |
| | `[ ! -f /path/file ]` | Inversione logica (NOT): il file NON esiste |
| **Numerico** | `[ $a -eq $b ]` | I due numeri sono uguali (*equal*) |
| | `[ $a -ne $b ]` | I due numeri sono diversi (*not equal*) |
| | `[ $a -lt $b ]` | Il primo numero è minore del secondo (*less than*) |
| | `[ $a -le $b ]` | Il primo numero è minore o uguale al secondo (*less or equal*) |
| **Stringhe** | `[ "$str1" = "$str2" ]` | Le due stringhe di testo sono identiche |
| | `[ "$str1" != "$str2" ]` | Le due stringhe di testo sono diverse |

*(Nota: gli operatori aritmetici e quelli per stringhe sono distinti per evitare ambiguità di tipo).*

#### Il Costrutto case
Struttura alternativa più leggibile rispetto a lunghe catene di `if/elif` quando si confronta una singola variabile con una serie di pattern:
```bash
case "$1" in
    valore1|valore2)
        # istruzioni
        ;;
    valore3)
        # istruzioni
        ;;
    *)
        # istruzioni di fallback se nessun pattern corrisponde
        ;;
esac
```
- Ogni pattern termina con una parentesi tonda chiusa `)`.
- Si possono specificare pattern alternativi separati dal carattere pipe `|` (operatore OR).
- Ogni blocco operativo deve terminare con il doppio punto e virgola `;;`.
- La voce jolly `*)` funge da clausola di fallback predefinita (equivalente a `else`).
- Il blocco si chiude con la parola chiave `esac`.

---

### Cicli Iterativi (Loops)

#### Il Ciclo for
Itera sequenzialmente attraverso una collezione predefinita e finita di elementi (parole, file espansi tramite globbing `*` o elenchi numerici generati tramite `seq`), eseguendo il blocco racchiuso tra `do` e `done`:
```bash
for VAR in elemento1 elemento2 elemento3; do
    echo "Elemento: $VAR"
done
```
- **Iterazione su file (globbing):** `for S in *; do ... done`
- **Iterazione su sequenze numeriche:** `for num in `seq 1 12`; do ... done`

#### Il Ciclo while
Ripete indefinitamente l'esecuzione del blocco di codice fintanto che la condizione logica specificata continua a restituire codice di uscita `0` (Vero):
```bash
while [ $i -lt 10 ]; do
    echo $i
    i=$(( $i + 1 ))
done
```
Viene utilizzato tipicamente per implementare contatori o per cicli interattivi che attendono una specifica condizione di input dall'utente tramite `read`.

## 🔗 Comandi Correlati

- [[test]]
- [[read]]
- [[grep]]
- [[seq]]
- [[touch]]
- [[wc]]
- [[exit]]
- [[scripting-di-shell]]
- [[operatori-di-controllo]]

