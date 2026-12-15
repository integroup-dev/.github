# .github – Modelli condivisi di integroup-dev

Repository speciale: i file qui sotto valgono per **tutti i progetti** dell'organizzazione.

| File | A cosa serve |
|---|---|
| `CONTRIBUTING.md` | Regole per chi sviluppa: account, branch, commit, pull request, revisione, sicurezza |
| `pull_request_template.md` | Modulo che compare in automatico a ogni nuova pull request |

Prima di iniziare a lavorare su un progetto, leggi `CONTRIBUTING.md`.

> Repository pubblico: contiene solo modelli e regole, mai codice o dati.
>
> ## Come si lavora

1. Ogni attività nasce in Linear e ha un codice `DEV-n`.
2. Il branch si chiama `tipo/dev-n-descrizione`, per esempio `feature/dev-12-login`.
3. La pull request usa il modulo automatico e indica `Closes DEV-n`.
4. Ogni pull request è approvata dal Revisore del codice, sempre diverso dall'autore, prima dell'unione in `main`.
5. Il rilascio in produzione è autorizzato dall'Approvatore dei rilasci.
