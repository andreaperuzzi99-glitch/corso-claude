---
name: confronto-offerte-gara
description: Confronta le offerte arrivate per una gara o una richiesta d'offerta (trasporti, servizi, forniture). Un subagente legge ogni offerta in parallelo e ricava prezzi unitari, importo annuo sulle quantità del capitolato, requisiti minimi, condizioni e riserve, con pagina e frase d'origine per ogni dato. Un secondo subagente, che non ha scritto le schede, ricontrolla ogni cifra e rifà i conti. Produce un foglio di confronto e un memo per la decisione di una pagina. Non richiede Python né altri programmi: Claude legge i file da sé. Usala quando l'ufficio acquisti chiede di confrontare, valutare o mettere in graduatoria offerte o preventivi, di dire quali offerte sono ammesse o escluse, di fare il quadro comparativo di una gara o il memo per l'aggiudicazione, anche se non dice «gara», «capitolato» o «subagenti».
---

# Confronto delle offerte di una gara

Metodo collaudato sulla gara per i trasporti della filiale di Bari di Brennari S.p.A. (sei offerte in PDF, Word ed Excel; quattro escluse per motivi nascosti in note e condizioni generali). Questa versione è fatta di sole istruzioni: **non usa script, non richiede Python né programmi installati**. Le pagine dei PDF, dei Word e dei fogli Excel le leggi tu con i tuoi strumenti di lettura.

## Regole fisse

- **Non si scrive ai fornitori** e non si invia niente a nessuno. I chiarimenti da chiedere si propongono nel memo.
- **I file della gara sono di sola lettura.** Non vanno modificati, rinominati, spostati né sovrascritti. Prima e dopo il lavoro elenca la cartella con le date di modifica e controlla che non siano cambiate.
- **Un nuovo file non ne sovrascrive mai uno esistente:** se il nome c'è già, scegli un altro nome o chiedi.
- **Ogni dato ha la sua fonte:** file, pagina (Word: sezione e paragrafo, oppure tabella e riga; Excel: foglio e cella) e la frase esatta tra virgolette, senza parafrasi.
- **Gli esiti di ammissibilità sono una proposta** per il responsabile del procedimento, non un provvedimento. I punti di qualità li assegna la commissione: tu riporti gli elementi dichiarati con la fonte, non i punteggi.
- **Non inventare.** Se un dato manca si scrive «non dichiarato». Se non riesci a leggere un file, dillo e chiedi come procedere.
- **Come si leggono i file.** Usa lo strumento di lettura dei file su ogni PDF, Word o Excel. Per un PDF di più di dieci pagine leggilo a blocchi indicando le pagine; se la lettura per pagine non funziona, leggilo per intero. Nei prompt dei subagenti scrivi sempre i **percorsi completi** dei file.

## Dove si scrive

- Nella cartella della gara, in una sottocartella nuova «Lavoro della gara»: le schede di ogni offerta e il rapporto di verifica, come file di testo (.md).
- Nella cartella della gara, i due file finali: «Confronto offerte» e «Memo per la decisione».

## Fasi

### 1. Preparazione (tu, nella sessione principale)

1. Elenca i file della cartella. Abbina ogni offerta ai suoi allegati: una lettera e il listino Excel della stessa offerta vanno allo **stesso** subagente.
2. Leggi il capitolato per intero e annota:
   - le voci di prezzo con le quantità stimate;
   - i requisiti minimi a pena di esclusione, con le loro sigle (R1, R2…);
   - il tetto d'importo e il divieto di supplementi o adeguamenti;
   - la clausola sulle condizioni in contrasto;
   - la validità, la durata, le penali;
   - la formula del punteggio prezzo e i criteri di qualità con i punti.
3. Scrivi la **sintesi fedele del capitolato** (voci, quantità, requisiti con le sigle, articoli) da incollare in ogni prompt dei subagenti. Scrivi nel prompt che è una sintesi e dai ai subagenti anche il percorso del capitolato integrale, che devono leggere per intero: la sintesi serve a partire, il capitolato fa fede.

### 2. Una scheda per offerta, un subagente per offerta in parallelo

Lancia tutti i subagenti **nello stesso messaggio**, in background. Usa il prompt di `references/prompt-subagente-offerta.md`, completando le parti tra ‹ ›. Ogni subagente scrive la sua scheda in «Lavoro della gara» con il formato di `references/formato-scheda.md` e risponde con un riassunto di dieci righe.

Mentre lavorano non leggere tu le offerte: le leggono loro. Quando finiscono, fai una tabella di riepilogo con: prezzi, importo dichiarato e ricalcolato, esiti R1…Rn, riserve gravi, ammissibilità.

Se il piano ha poco margine, lancia i subagenti a gruppi di tre.

### 3. Verifica indipendente

Lancia **un** subagente verificatore che non ha scritto nessuna scheda, con il prompt di `references/prompt-verificatore.md`. Poi ricontrolla **tu** le frasi che decidono le esclusioni, rileggendole sulla pagina d'origine: una per volta, non serve rileggere tutto.

Se il verificatore trova errori, **non correggere le schede a mano**: usa i valori giusti nel foglio e indica nel foglio da dove vengono.

I controlli sono tanti: nel foglio «Verifica» raggruppali per offerta e per esito, ed elenca uno per uno solo quelli che non sono «confermato».

### 4. Il foglio «Confronto offerte»

Crealo come file Excel (.xlsx) con gli strumenti che hai. Se non riesci a crearlo, consegna **un solo file Markdown** «Confronto offerte.md» con le sette tabelle una sotto l'altra e i calcoli scritti per esteso (non una serie di .csv). I fogli, o le tabelle, sono questi:

1. **Sintesi**: una riga per offerta, con importo ricalcolato, importo effettivo con i supplementi, esito (ammessa o esclusa), motivo in una riga, punteggio prezzo e graduatoria.
2. **Prezzi e fonti**: una riga per voce e offerta, con prezzo unitario, quantità del capitolato e importo.
3. **Requisiti**: una riga per requisito e offerta, con l'esito e la frase d'origine.
4. **Condizioni e riserve**: ogni riserva, con l'articolo del capitolato con cui contrasta e la gravità.
5. **Qualità**: gli elementi dichiarati per ciascun criterio, senza punteggi.
6. **Verifica**: l'esito del verificatore, controllo per controllo.
7. **Note e metodo**: le ipotesi, le conversioni di unità, chi ha letto e chi ha verificato.

I totali e il punteggio prezzo siano **formule**, non numeri scritti a mano:
- importo ricalcolato = somma di prezzo × quantità;
- differenza con l'importo dichiarato;
- verifica del tetto d'importo;
- punteggio prezzo con la formula del capitolato, calcolato solo fra le offerte ammesse;
- graduatoria.

Dopo averlo creato, controlla che i valori siano uguali a quelli della verifica.

**Supplementi non fissi.** Se un supplemento è una percentuale variabile o non si può calcolare (giacenze, fermi, riconsegne), scrivi l'ipotesi usata per la stima, elenca gli altri senza importo e indica quanto potrebbe salire il totale prima di toccare il tetto d'importo.

**Poche offerte.** Punteggio prezzo e graduatoria si calcolano solo se c'è almeno un'offerta ammessa; altrimenti scrivi «non attribuiti» e il perché. Con una sola offerta il confronto è con il capitolato, non fra offerte.

### 5. Il «Memo per la decisione» (una pagina A4)

Crealo come file Word (.docx) con gli strumenti che hai; se non riesci, consegnalo in Markdown, e in quel caso tienilo sotto le **450 parole**, perché una pagina non si può misurare. Struttura:

1. **Intestazione**: l'ufficio, il titolo con il numero di gara, il destinatario (il responsabile del procedimento indicato nel capitolato), la data.
2. **Decisione richiesta e proposta**: a chi aggiudicare, per quanto, e la scadenza per decidere. Se nessuna offerta è ammessa, la proposta è «nessuna aggiudicazione» con i passi per ripartire. Se la scadenza è già passata, dillo in una riga, senza dare indicazioni giuridiche.
3. **Tabella con tutte le offerte**: importo ricalcolato, esito, motivo in una riga. Sotto, una nota se un totale dichiarato è diverso da quello ricalcolato.
4. **Perché** l'offerta proposta: prezzo, qualità sui criteri del capitolato, requisiti.
5. **Da sapere prima di firmare**: l'esclusione più delicata (di solito quella di chi era più basso sulla carta), i chiarimenti da chiedere, il peso della qualità se il distacco sul prezzo è piccolo.
6. **Prossimi passi** numerati e una riga di metodo: chi ha letto, chi ha verificato, quante citazioni e cifre sono state confermate.

Il memo sta in **una sola pagina**: se sfora, accorcia il testo, non i caratteri (minimo 9,5 punti per il testo e 7,5 per le note).

### 6. Consegna

Salva i due file nella cartella della gara senza sovrascrivere niente. Ricontrolla le date dei file originali. Nel messaggio finale metti: la proposta, la tabella delle offerte, i punti da tenere presenti e gli intoppi, detti chiaramente. Chiedi se archiviare le schede e la verifica accanto ai due file: servono se un escluso contesta.

## Trappole viste nelle offerte (cercale sempre)

| Trappola | Esempio reale (gara di Bari) | Dove si nasconde |
|---|---|---|
| Quantità cambiate dall'offerente | Una navetta su 46 viaggi invece di 50, totale dichiarato più basso di 5.960 € | nota in caratteri piccoli sotto la tabella |
| Condizioni generali allegate «parte integrante» | Contributo carburante del 9,5% al mese, giacenze, fermo mezzo | seconda pagina, corpo 6–7 pt |
| Requisito rispettato solo in parte | 72 ore per due località contro le 48 richieste, più una dichiarazione generica di conformità | tabella dei tempi del Word |
| Minimo rispettato solo a pagamento | Polizza da 30.000 €, «elevabile con sovrapprezzo da concordare» | paragrafo sull'assicurazione |
| Lettera e tabella in disaccordo | 10,20 € nella lettera, 11,20 € in tabella | lettera di accompagnamento |
| Tetto superato | 217.640 € contro 210.000 € | totale della tabella |
| Listino Excel con totali scritti a mano | Nessuna formula, ma i conti tornano | foglio Listino |
| Servizio subaffidato o limitato | Navetta affidata a un partner, sponde «su prenotazione 24 h prima» | descrizione del servizio |
| Validità senza decorrenza | «120 giorni» senza dire da quando | chiusura della lettera |

Regola sui totali: **conta l'importo ricalcolato sulle quantità del capitolato**, non quello dichiarato. I supplementi vietati si stimano a parte, come «importo effettivo», e non entrano nel punteggio.

## Intoppi noti

- **Limite d'uso raggiunto a metà lavoro:** i subagenti si fermano. Il lavoro resta salvato: dopo il reset riprendili con un messaggio allo stesso subagente invece di lanciarne di nuovi. Prima controlla quali schede sono già scritte.
- **I file consegnati possono essere rinominati** dopo la consegna. Prima di rilavorare su una gara già fatta, elenca la cartella invece di cercare i nomi originali.
