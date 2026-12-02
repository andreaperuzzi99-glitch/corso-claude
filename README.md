# Corso «Claude AI in azienda» · skill per i partecipanti

Materiale del corso CFMT «Claude AI in azienda» (Ed.02, 3 dicembre 2026). Azienda, persone e dati degli esempi sono di fantasia (Brennari S.p.A., filiale di Bari).

## Che cosa c'è

| Cartella / file | Che cosa fa |
|---|---|
| `avvia-sincronia-github/` · `.skill` · `.zip` | Avvia la sincronia fra Claude e il **tuo** repository GitHub privato, nei due versi: istruzioni generali, memoria, istruzioni di progetto, CLAUDE.md |
| `ferma-sincronia-github/` · `.skill` · `.zip` | Ferma la sincronia: ultima copia, stato «ferma», niente cancellato |
| `confronto-offerte-gara/` · `.skill` · `.zip` | Il metodo del passo 2 (gara trasporti): confronta le offerte con un subagente per offerta e un verificatore delle cifre. Solo istruzioni, nessun programma da installare |

## Come si scaricano

- **Un file alla volta:** clicca il file `.skill` (o `.zip`) › in alto a destra **Download raw file** (freccia verso il basso).
- **Tutto insieme:** pulsante verde **Code › Download ZIP**, poi scompatta. Dentro trovi le cartelle e i file `.skill`.

## Come si installano

**Claude sul web o nell'app (anche Free):** nel menu a sinistra **Plugin** › **Aggiungi** › **Carica plugin** › scegli i due file `.skill` (anche insieme; vanno bene anche gli `.zip`). Le trovi poi fra i tuoi plugin. Se il caricamento non va: Impostazioni › Funzionalità › attiva l'esecuzione di codice e la creazione di file.
Le skill caricate così valgono anche nella **scheda Code** dell'app desktop (apri una sessione nuova).

**Account aziendali (Team, Enterprise):** l'amministratore può aver spento le skill o i connettori. In quel caso usa il prompt di riserva qui sotto, oppure incolla il testo di `SKILL.md` all'inizio della chat.

## Come si usano

- «**Avvia la sincronia con GitHub**»: la prima volta Claude ti chiede l'indirizzo del tuo repository privato e i testi da copiare (istruzioni, memoria, istruzioni di progetto).
  - **Scheda Code:** fa tutto con git nella cartella di lavoro. La prima volta l'accesso a GitHub lo fai tu (finestra del browser su Windows; sul Mac un codice di accesso che incolli nel Terminale, mai nella chat).
  - **Web / Free:** Claude prepara i file, tu li carichi su GitHub con **Add file › Upload files**; nel verso opposto Claude li legge dal Progetto (Contesto › **+** › **GitHub**, poi l'icona **Sincronizza ora** sulla tessera del repository quando cambiano).
- «**Ferma la sincronia con GitHub**»: ultima copia e stop.

Su GitHub vanno **solo i testi delle istruzioni**: mai documenti di lavoro, dati di clienti, password o codici.

## Prompt di riserva

Se non riesci a scaricare o a caricare il file `.skill`, incolla questo in una chat nuova di Claude:

```
Crea due skill, «avvia-sincronia-github» e «ferma-sincronia-github», ricopiando parola per parola il testo dei due file SKILL.md che trovi a questi indirizzi:
https://raw.githubusercontent.com/andreaperuzzi99-glitch/corso-claude/main/avvia-sincronia-github/SKILL.md
https://raw.githubusercontent.com/andreaperuzzi99-glitch/corso-claude/main/ferma-sincronia-github/SKILL.md
Per ognuna crea una cartella col nome della skill e dentro il file SKILL.md, poi dammi le due skill pronte da salvare o da caricare da Plugin › Aggiungi › Carica plugin.
```

Se Claude non riesce ad aprire gli indirizzi, usa il **prompt di riserva lungo**, che contiene già tutte le istruzioni: è nel file [`prompt-di-riserva.txt`](prompt-di-riserva.txt).

## Condividere con altri chatbot

Il tuo repository privato si collega anche ad altri assistenti. Per esempio in **ChatGPT**: Impostazioni › Plugin › **GitHub** › collega l'account, poi in una chat «Usa le istruzioni di istruzioni-generali.md dal mio repository». ChatGPT legge i file; per scriverli si torna a Claude.
