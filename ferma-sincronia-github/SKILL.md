---
name: ferma-sincronia-github
description: Ferma la sincronia fra Claude e il repository GitHub privato dell'utente, avviata con la skill avvia-sincronia-github. Fa un'ultima sincronia nei due versi, segna lo stato «ferma», toglie la regola automatica (CLAUDE.md nella scheda Code, istruzioni del Progetto sul web) e lascia intatti la cartella, la copia su GitHub e la sua cronologia. Funziona nella scheda Code dell'app desktop (git) e nella conversazione sul web, anche col piano Free. Usala quando l'utente chiede di fermare, sospendere, spegnere, interrompere o disattivare la sincronia o il backup su GitHub, di «non mandare più niente su GitHub», o di scollegare Claude dal suo repository.
---

# Ferma la sincronia con GitHub

Fermare **non cancella niente**: la cartella di lavoro, il repository su GitHub e la sua cronologia restano. Si smette solo di aggiornarli. Per riprendere basta la skill **avvia-sincronia-github**.

L'utente non è un tecnico: frasi brevi, un passo alla volta. Prima di ogni azione che scrive su GitHub di' che cosa stai per fare.

## Regole fisse

1. **Mai chiedere, leggere o scrivere password, codici o token.**
2. **Mai cancellare** file, cartelle o repository, mai `git push --force`. Se l'utente vuole eliminare il repository, spiegagli dove farlo (github.com › repository › Settings › in fondo «Delete this repository») e lascia che lo faccia lui.
3. Se l'ultima sincronia trova un conflitto, fermati e chiedi quale versione tenere.

## Dove siamo?

- Puoi eseguire comandi nel terminale (scheda **Code**) → **parte Pro**.
- Conversazione sul web, anche **Free** → **parte Free**.

---

## Parte Pro · scheda Code (con git)

1. **Trova la sincronia.** Nella cartella principale (o in quella superiore, se la sessione è in una sottocartella): `git rev-parse --show-toplevel` e leggi `STATO-SINCRONIA.md`. Se non c'è, di' che in questa cartella la sincronia non è mai stata avviata e fermati.
2. **Ultima sincronia, nei due versi.**
   - Se ci sono modifiche locali (`git status --short`), prima `git add -A` e commit. Poi `GIT_TERMINAL_PROMPT=0 git pull --rebase --autostash` (su Windows in PowerShell: `$env:GIT_TERMINAL_PROMPT=0; git pull --rebase --autostash`). Se arrivano cambiamenti a `istruzioni-generali.md`, `memoria.md` o `istruzioni-progetto-*.md`, mostra il testo e di' dove incollarlo. In caso di conflitto: `git rebase --abort` e chiedi.
   - Chiedi se istruzioni generali, memoria o istruzioni di progetto sono cambiate dall'ultima volta; se sì, fatti incollare il testo e aggiorna il file.
3. **Togli la regola automatica.** Nel `CLAUDE.md` della cartella principale sostituisci tutto il blocco fra `<!-- sincronia-github: inizio -->` e `<!-- sincronia-github: fine -->` (segni compresi) con:

   ```
   <!-- sincronia-github: inizio -->
   ## Sincronia con GitHub (ferma)
   Ferma dal <data>. Non eseguire git pull né git push in questa cartella. Per riprenderla: skill avvia-sincronia-github.
   <!-- sincronia-github: fine -->
   ```

   Il resto del `CLAUDE.md` non si tocca.
4. **Segna lo stato.** In `STATO-SINCRONIA.md`: «Stato: **ferma**», data e ora dell'ultima sincronia, e una riga nello storico («<data e ora> · fermata»).
5. **Ultimo invio:** `git add -A`, `git status --short` (solo i testi di istruzioni), `git commit -m "Sincronia fermata"`, `GIT_TERMINAL_PROMPT=0 git push`. Controlla con `git status -sb`: la prima riga non deve dire «ahead» né «behind».
6. **Chiudi.** Di' all'utente in tre righe: la sincronia è ferma, su GitHub c'è la copia aggiornata al <data e ora>, la cartella e il repository restano come sono.
   Se l'utente vuole anche **staccare** la cartella dal repository, e solo se lo chiede: `git remote remove origin` (la cartella `.git` e la cronologia restano). Se vuole togliere a git l'accesso al suo account, spiegagli che lo fa lui: su Windows da «Gestione credenziali» (voce git:https://github.com), sul Mac da «Accesso Portachiavi» (voce github.com), e su github.com può revocare il token in Settings › Developer settings.

---

## Parte Free · conversazione sul web

1. **Ultima lettura da GitHub.** Se nel Progetto c'è il repository fra il Contesto, chiedi all'utente di cliccare, nel Contesto del Progetto, l'icona **Sincronizza ora** (due frecce in cerchio) sulla tessera del repository, e poi confronta i file con le istruzioni attuali: se qualcosa è cambiato su GitHub, mostra il testo da incollare nelle impostazioni.
2. **Ultimi file per GitHub.** Chiedi se istruzioni generali, memoria o istruzioni di progetto sono cambiate; per quelle cambiate crea i **file scaricabili** aggiornati (stessi nomi: `istruzioni-generali.md`, `memoria.md`, `istruzioni-progetto-<nome>.md`, con in testa `*Copiato da Claude il <data e ora>.*`). Crea sempre `STATO-SINCRONIA.md` con «Stato: **ferma**», data e ora, e la riga nello storico «<data e ora> · fermata».
3. **Caricamento.** Guida l'utente: scarica i file › apre il repository su github.com › **Add file › Upload files** › trascina › **Commit changes**.
4. **Togli il promemoria.** Ricorda all'utente di togliere dalle **istruzioni del Progetto** la riga «Sincronia GitHub attiva: …».
5. **Se vuole staccare del tutto** (solo se lo chiede):
   - nel Progetto, riquadro Contesto: rimuovere il repository GitHub (la **✕** in alto a destra sulla tessera del repository);
   - per togliere a Claude l'accesso a GitHub: Impostazioni › **Connettori** › GitHub › Disconnetti; e su github.com › Settings › Applications si può revocare l'app di Claude.
   Queste azioni le fa l'utente: tu spieghi dove.
6. **Chiudi.** Tre righe: la sincronia è ferma, su GitHub c'è l'ultima copia, niente è stato cancellato.
