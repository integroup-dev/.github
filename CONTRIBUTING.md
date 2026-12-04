# Regole per lo sviluppo nei progetti di integroup-dev

Questo documento vale per tutti i repository dell'organizzazione **integroup-dev**.
Va letto prima di scrivere la prima riga di codice.

---

## 1. Accesso e account

- Si lavora solo con il **proprio** account GitHub. Gli account non si condividono mai.
- I nuovi sviluppatori usano un account dedicato, registrato con l'email aziendale `@integroup.eu`.
- L'autenticazione a due fattori (2FA) sull'account GitHub è obbligatoria.
- Gli accessi ai repository vengono concessi uno per uno, solo ai progetti su cui si lavora.
- Quando si lascia l'azienda, l'account viene rimosso dall'organizzazione e perde ogni accesso.

## 2. Come si lavora su un progetto

1. **Clonare** il repository dall'organizzazione (una volta sola):
   ```bash
   git clone https://github.com/integroup-dev/<nome-repository>.git
   cd <nome-repository>
   ```
2. Configurare l'ambiente locale seguendo il `README.md` del progetto.
3. Le variabili d'ambiente vanno in un file `.env` locale, **mai** nel repository.

## 3. Regola d'oro: nessun commit diretto su `main`

`main` contiene solo codice rivisto e approvato. Ogni modifica, anche di una riga,
nasce su un branch separato e torna in `main` solo tramite pull request approvata.

### Nomi dei branch

Formato: `tipo/DEV-<numero>-descrizione-breve`, in minuscolo e con trattini.

| Prefisso    | Quando si usa                               | Esempio                           |
|-------------|---------------------------------------------|-----------------------------------|
| `feature/`  | Nuova funzionalità                          | `feature/DEV-12-export-pdf`       |
| `fix/`      | Correzione di un bug                        | `fix/DEV-15-errore-login`         |
| `security/` | Correzione di sicurezza                     | `security/DEV-20-rls-report`      |
| `chore/`    | Dipendenze, configurazione, documentazione  | `chore/DEV-21-aggiorna-librerie`  |

`DEV-<numero>` è il codice dell'attività su Linear: ogni branch corrisponde a una sola attività.

### Ciclo di un branch

```bash
git switch main && git pull                     # 1. parti da main aggiornato
git switch -c feature/DEV-12-export-pdf         # 2. crea il branch
git add . && git commit -m "Aggiunge il pulsante di esportazione"   # 3. commit piccoli
git push -u origin feature/DEV-12-export-pdf    # 4. pubblica il branch
```

5. Su GitHub apri la pull request verso `main` e compila il modulo che compare.
6. Attendi la revisione.
7. Dopo il merge: `git switch main && git pull` ed elimina il branch locale
   con `git branch -d feature/DEV-12-export-pdf`.

## 4. Commit

- Piccoli e frequenti: un commit = un cambiamento logico.
- Messaggio in italiano, all'indicativo presente, che dice cosa fa il commit:
  `Aggiunge la validazione dell'email`, `Corregge il calcolo del totale`.
- Mai committare segreti, file `.env`, dump di database o dati dei clienti.

## 5. Pull request

- Titolo: `[DEV-123] Descrizione breve` (ad esempio `[DEV-12] Aggiunge l'esportazione dei report in PDF`).
- Il modulo della pull request compare in automatico: **va compilato in ogni sezione**,
  compresa la checklist di sicurezza. Una PR con il modulo incompleto viene rimandata indietro.
- Scrivi `Closes DEV-123` per collegare la PR all'attività su Linear.
- Una PR = una attività. Se diventa troppo grande, si divide.

## 6. Revisione e merge

- Le pull request vengono rivedute e unite in `main` **solo da Stiven Hoxha e Alessandro**.
- Nessuno approva né unisce la propria pull request.
- Chi rivede controlla il codice (scheda *Files changed*), prova l'anteprima di staging
  e verifica il modulo compilato, poi sceglie:
  - **Approve** e **Merge pull request**, se è tutto a posto;
  - **Request changes**, se servono correzioni: l'autore le fa sullo stesso branch.
- Dopo il merge il branch su GitHub si elimina (*Delete branch*).

## 7. Sicurezza

- Il codice segue la **Procedura di sviluppo sicuro di inteGroup** (OWASP Top 10).
- Controlli di accesso e validazione sempre lato server; Row Level Security su ogni nuova tabella.
- Nessuna query costruita concatenando input dell'utente.
- Nessun segreto nel codice, nei log o nel frontend: si usano le variabili d'ambiente.
- Nuove librerie solo se necessarie, mantenute e senza vulnerabilità note.
  Gli avvisi di **Dependabot** vanno gestiti, non ignorati.
- Il codice scritto con strumenti di intelligenza artificiale segue la stessa revisione;
  negli strumenti esterni non si incollano segreti né dati dei clienti.
- Una vulnerabilità o un segreto esposto si segnala subito a Stiven o Alessandro.

## 8. Quando un'attività è finita

Un'attività è finita solo quando:

1. il codice è rivisto e approvato da Stiven o Alessandro;
2. i criteri di accettazione sono verificati nell'anteprima di staging;
3. la checklist di sicurezza della pull request è completa;
4. il codice è unito in `main` e l'attività su Linear è in **Done**.

---

Domande o dubbi: scrivi nel canale `#dev` su Slack.
