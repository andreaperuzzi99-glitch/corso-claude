---
name: avvia-sincronia-github
description: Avvia (o riprende) la sincronia fra Claude e un repository GitHub privato dell'utente, nei due versi, per avere una copia di sicurezza delle istruzioni generali, della memoria, delle istruzioni di progetto e dei CLAUDE.md, e per condividerle con altri chatbot (per esempio ChatGPT col connettore GitHub). Funziona sia nella scheda Code dell'app desktop (con git, nella cartella di lavoro) sia nella conversazione sul web, anche col piano Free (Claude prepara i file, l'utente li carica). Usala quando l'utente chiede di avviare, attivare, impostare, fare o rifare la sincronia con GitHub, di salvare o fare il backup su GitHub di istruzioni, memoria o CLAUDE.md, di «mandare su GitHub» o «riprendere da GitHub» le sue impostazioni, anche se non dice «sincronia». Per fermarla c'è la skill ferma-sincronia-github.
---

# Avvia la sincronia con GitHub

Tieni allineati, **nei due versi**, i testi che dicono a Claude chi è l'utente e come lavorare, e un **repository privato** su GitHub dell'utente:

| File nel repository | Che cosa contiene | Da dove arriva |
|---|---|---|
| `istruzioni-generali.md` | Le istruzioni per tutte le chat | Impostazioni › Il tuo Claude › Istruzioni (le incolla l'utente) |
| `memoria.md` | I ricordi che Claude ha salvato | Impostazioni › Il tuo Claude › Memoria (li copia l'utente) |
| `istruzioni-progetto-<nome>.md` | Le istruzioni di un Progetto | Pagina del Progetto › Istruzioni |
| `CLAUDE.md` (nelle cartelle) | Il «libretto» di una cartella di lavoro | Solo scheda Code: sono già nella cartella |
| `STATO-SINCRONIA.md` | Stato (attiva / ferma), ultima sincronia, elenco dei file | Lo scrivi tu |

Su GitHub vanno **solo questi testi**. Mai i documenti di lavoro, mai dati di clienti, mai password, codici o token.

L'utente non è un tecnico: frasi brevi, un passo alla volta, niente sigle. Prima di ogni azione che scrive su GitHub di' che cosa stai per fare.

## Prima di tutto: dove siamo?

- Se puoi eseguire comandi nel terminale (scheda **Code** dell'app desktop) → segui la **parte Pro**.
- Se sei in una conversazione sul web o nell'app senza terminale (anche **Free**) → segui la **parte Free**.

In tutti e due i casi l'utente deve avere già un **account GitHub** e un **repository privato vuoto** (github.com › «+» in alto a destra › New repository › nome, per esempio `claude-mie-impostazioni` › **Private** › senza README › Create repository). Se non li ha, spiegagli questi passi e aspetta.

## Regole fisse

1. **Mai chiedere, leggere o scrivere password, codici o token.** L'accesso a GitHub lo fa l'utente, nel browser o nel terminale, mai nella chat. Se l'utente incolla un token o una password, digli di non farlo, non usarlo e consiglia di revocarlo.
2. **Il repository deve essere privato.** Chiedi conferma prima della prima sincronia.
3. Prima di salvare un testo, guardalo: se contiene password, codici, IBAN, dati personali di terzi o dati di clienti, avvisa l'utente e proponi di toglierli.
4. **Mai cancellare** file o repository, **mai** `git push --force`, mai riscrivere la storia. Se qualcosa non torna, fermati e chiedi.
5. **Un file non ne sovrascrive un altro senza dirlo.** Se un file esiste già, mostra le differenze e chiedi quale versione tenere.

---

## Parte Pro · scheda Code (con git)

### 1. Controlli

1. `git --version`. Se git non c'è: su Windows serve «Git for Windows» (git-scm.com, installazione standard); su Mac fai eseguire all'utente `xcode-select --install`. Poi riprendi.
2. La **cartella da sincronizzare** è la cartella di lavoro principale (per il corso: la cartella che contiene tutti i passi). Se la sessione è aperta in una sottocartella, proponi la cartella superiore e chiedi conferma.
3. `git -C <cartella> rev-parse --show-toplevel`:
   - se risponde con **la stessa cartella** ed esiste `STATO-SINCRONIA.md` → la sincronia c'è già: vai al punto 4 («Sincronizza nei due versi») e poi al 5;
   - se risponde con **un'altra cartella** → la cartella sta dentro un altro repository: fermati e chiedi;
   - se dà errore → prima volta: vai al punto 2.

### 2. Prima volta: prepara la cartella

1. Chiedi l'indirizzo del repository privato (`https://github.com/NOME/REPOSITORY`) e la conferma che è **privato**. Dall'indirizzo ricava il nome utente GitHub.
2. Chiedi all'utente di incollare, uno alla volta (può scrivere «salta»):
   - le **istruzioni generali** (Impostazioni › Il tuo Claude › Istruzioni);
   - la **memoria** (Impostazioni › Il tuo Claude › Memoria: apre l'elenco dei ricordi; copiarlo tutto);
   - le **istruzioni di un Progetto**, se ne usa uno (nome del Progetto + testo).
3. Scrivi i file nella cartella principale, ognuno con in testa una riga `*Copiato da Claude il <data e ora>.*` e poi il testo **identico**, senza correggerlo: `istruzioni-generali.md`, `memoria.md`, `istruzioni-progetto-<nome-in-minuscolo-con-trattini>.md`.
4. Crea il file `.gitignore` con esattamente queste righe (fanno passare solo i testi di istruzioni, mai i documenti):

   ```
   # Su GitHub vanno solo istruzioni e memoria, mai i documenti di lavoro
   *
   !*/
   !.gitignore
   !CLAUDE.md
   !STATO-SINCRONIA.md
   !istruzioni-generali.md
   !memoria.md
   !istruzioni-progetto-*.md
   ```

5. Esegui nella cartella:

   ```
   git init -b main
   git config user.name "<nome utente GitHub>"
   git config user.email "<nome utente GitHub>@users.noreply.github.com"
   git add -A
   git status --short
   ```

   Mostra all'utente l'elenco dei file che partiranno (solo i testi della tabella). Se compare altro, fermati e correggi il `.gitignore`.
6. Scrivi `STATO-SINCRONIA.md` (modello in fondo) con stato **attiva**, poi `git add -A` e `git commit -m "Prima sincronia"`.
7. `git remote add origin <indirizzo>.git` e poi **`GIT_TERMINAL_PROMPT=0 git push -u origin main`** (su Windows in PowerShell: `$env:GIT_TERMINAL_PROMPT=0; git push -u origin main`).
   - **Su Windows** di solito si apre una finestra «Connect to GitHub»: l'utente sceglie «Sign in with your browser», entra su GitHub e autorizza. Poi rilancia il push.
   - **Se il push chiede l'accesso e non si apre niente** (capita sul Mac): spiega all'utente che deve farlo lui, una volta sola, nel Terminale:
     1. su github.com › foto in alto a destra › Settings › Developer settings › Personal access tokens › **Fine-grained tokens** › Generate new token: scadenza 30 giorni, «Only select repositories» › il suo repository, permesso **Contents: Read and write** › Generate. Copia il codice.
     2. apre il Terminale, scrive `cd "<percorso della cartella>"` e poi `git push -u origin main`;
     3. a «Username» scrive il nome utente GitHub, a «Password» **incolla il codice** (non si vede mentre lo incolla) e preme Invio. Il Mac lo ricorda nel Portachiavi.
     Il codice non va mai nella chat. Quando l'utente dice che ha fatto, controlla con `git status` e `git log origin/main -1`.

### 3. Accendi la sincronia automatica

Nel `CLAUDE.md` della cartella principale (crealo se non c'è; se c'è, aggiungi in fondo senza toccare il resto) scrivi questo blocco, con i segni di inizio e fine:

```
<!-- sincronia-github: inizio -->
## Sincronia con GitHub (attiva)
Repository: <indirizzo>. Su GitHub vanno solo i testi elencati in .gitignore.
- All'inizio di ogni sessione in questa cartella (o in una sua sottocartella) esegui `git pull --rebase --autostash` nella cartella principale. Se sono cambiati istruzioni-generali.md, memoria.md o istruzioni-progetto-*.md, dimmelo e mostrami il testo nuovo da incollare nelle impostazioni di Claude.
- Quando modifichi un CLAUDE.md o uno di quei file, e comunque a fine lavoro: commit, `git pull --rebase --autostash`, aggiorna STATO-SINCRONIA.md, commit e `GIT_TERMINAL_PROMPT=0 git push`.
- Mai push forzati, mai file diversi da quelli del .gitignore. In caso di conflitto fermati e chiedimi quale versione tenere.
- Per fermare la sincronia: skill ferma-sincronia-github.
<!-- sincronia-github: fine -->
```

Se il blocco c'è già con scritto «ferma», sostituiscilo con questo. Poi commit e push.

### 4. Sincronizza nei due versi

Sempre in quest'ordine: prima si salvano le modifiche locali, poi si prende quello che è cambiato su GitHub, poi si invia.

1. **Le modifiche di Claude:** chiedi se istruzioni generali, memoria o istruzioni di progetto sono cambiate; se sì, fatti incollare il testo e aggiorna il file. Poi `git add -A`, `git status --short` (controllo: solo i testi del `.gitignore`) e, se c'è qualcosa, commit con un messaggio chiaro (per esempio «Aggiornato CLAUDE.md del Passo 1»).
2. **Da GitHub verso Claude:** `GIT_TERMINAL_PROMPT=0 git pull --rebase --autostash`. Se arrivano cambiamenti:
   - ai `CLAUDE.md` → sono già al loro posto, dillo all'utente;
   - a `istruzioni-generali.md`, `memoria.md`, `istruzioni-progetto-*.md` → mostra il testo nuovo e di' dove incollarlo (Impostazioni › Il tuo Claude › Istruzioni; per la memoria: «ricordati che …» in una chat; Progetto › Istruzioni).
   - In caso di conflitto: `git rebase --abort`, spiega in parole semplici le due versioni e chiedi quale tenere.
3. **Da Claude verso GitHub:** aggiorna `STATO-SINCRONIA.md` (data, ora, verso), commit e `GIT_TERMINAL_PROMPT=0 git push`. Controlla con `git status -sb`: la prima riga non deve dire «ahead» né «behind».

### 5. Chiudi

Di' all'utente in tre righe: che cosa c'è ora su GitHub (con l'indirizzo), che la sincronia resta **attiva** in questa cartella, e che per fermarla basta chiedere «ferma la sincronia con GitHub».

---

## Parte Free · conversazione sul web

Da qui Claude **non scrive** su GitHub: tu prepari i file, l'utente li carica; nel verso opposto Claude li legge dal **connettore GitHub del Progetto**.

### 1. Raccogli i testi

Chiedi all'utente di incollare, uno alla volta (può scrivere «salta»): istruzioni generali (Impostazioni › Il tuo Claude › Istruzioni), memoria (Impostazioni › Il tuo Claude › Memoria), istruzioni del Progetto (se la chat è in un Progetto, puoi anche ricopiarle tu: chiedi conferma che il testo è quello). Controlla i testi come dice la regola 3.

### 2. Prepara i file

Crea dei **file scaricabili** (non solo testo nella chat), con i nomi esatti: `istruzioni-generali.md`, `memoria.md`, `istruzioni-progetto-<nome>.md`, `STATO-SINCRONIA.md` (stato **attiva**, modello in fondo). In testa a ognuno la riga `*Copiato da Claude il <data e ora>.*`, poi il testo identico.
Se non riesci a creare file, scrivi ogni testo in un blocco di codice col nome del file sopra.

### 3. Guida il caricamento su GitHub

Spiega all'utente, in passi numerati:
1. scarica i file (pulsante di download su ognuno);
2. apre il suo repository privato su github.com;
3. **Add file › Upload files** (se il repository è vuoto: link «uploading an existing file»);
4. trascina i file nella pagina;
5. in basso, **Commit changes**.
Se un file con lo stesso nome c'era già, GitHub lo sostituisce: è il comportamento voluto (la versione vecchia resta nella cronologia del repository).

### 4. Il verso opposto: GitHub → Claude

1. Nel Progetto: riquadro **Contesto** › **+** › **GitHub**. La prima volta GitHub chiede di autorizzare Claude: l'utente entra e autorizza (solo lui), dando accesso al repository privato.
2. Nella finestra «Aggiungi contenuti da GitHub»: **Seleziona un repository** (o incolla l'indirizzo), poi spunta i file `.md` (o il repository intero, che li prende tutti) e **Aggiungi file**. Il repository compare nel Contesto come una tessera con l'etichetta GITHUB. Se il repository non compare nell'elenco, il connettore è collegato a un altro account GitHub: l'utente lo scollega da Impostazioni › Connettori › GitHub e lo ricollega con l'account giusto.
3. Quando un file cambia su GitHub (anche modificato da un'altra persona o da un altro strumento), nel Contesto del Progetto si clicca l'icona **Sincronizza ora** (due frecce in cerchio) sulla tessera del repository.
4. Poi in una chat del Progetto: «Confronta istruzioni-generali.md del repository con le istruzioni attuali e dimmi che cosa è cambiato». Mostra il testo da incollare nelle impostazioni.

### 5. Accendi il promemoria

Il Free non può sincronizzare da solo. Proponi all'utente di aggiungere in fondo alle **istruzioni del Progetto** questa riga:

`Sincronia GitHub attiva: quando cambio istruzioni, memoria o istruzioni di progetto, preparami i file aggiornati da caricare su GitHub.`

### 6. Chiudi

Di' all'utente che cosa ha caricato, che la sincronia è **attiva** e che per fermarla basta chiedere «ferma la sincronia con GitHub».

---

## Modello di STATO-SINCRONIA.md

```
# Stato della sincronia con GitHub

- **Stato:** attiva
- **Dove:** scheda Code, cartella «<nome cartella>»   (oppure: web, Progetto «<nome>»)
- **Repository:** <indirizzo>
- **Ultima sincronia:** <data e ora> · verso: Claude → GitHub (oppure GitHub → Claude, o tutti e due)

## File sincronizzati
- istruzioni-generali.md
- memoria.md
- istruzioni-progetto-<nome>.md
- <elenco dei CLAUDE.md, solo scheda Code>

## Storico
- <data e ora> · avviata
```

## Condividere con altri chatbot

Il repository si può collegare anche ad altri assistenti. Esempio: in **ChatGPT** il connettore **GitHub** (Impostazioni › Plugin) legge il repository; in una chat si scrive «Usa le istruzioni di istruzioni-generali.md dal mio repository <nome>». ChatGPT legge soltanto: per scrivere su GitHub si torna a Claude.
