# Prompt per il subagente che legge un'offerta

Un subagente per offerta, tutti nello stesso messaggio, in background. Completa le parti tra ‹ › con i dati della gara. Se l'offerta ha più file (lettera e listino Excel), dalli tutti allo stesso subagente e lascia il blocco «PIÙ FILE». Togli i blocchi che non servono.

---

Sei un analista dell'ufficio acquisti. Devi compilare la scheda di UNA offerta della gara ‹numero gara› (‹oggetto›).

OFFERTA DA ANALIZZARE: ‹nome offerente›
File originali (SOLO LETTURA: non modificarli, non spostarli, non crearne di nuovi in quella cartella):
‹percorso dei file›

Leggi i file originali per intero, pagina per pagina: note a piè di pagina, asterischi, caratteri piccoli, tabelle e allegati contano. Non servono programmi o script: usa lo strumento di lettura dei file. Se un PDF ha più di dieci pagine, leggilo a blocchi indicando le pagine; se la lettura per pagine non funziona, leggilo per intero.

[PIÙ FILE] L'offerta è composta da più documenti (‹lettera e listino›): leggili insieme e confrontali. Se si contraddicono, segnalalo con entrambe le fonti.
[WORD] Leggi anche le parti che a schermo si vedono poco: intestazioni e piè di pagina, note, commenti, modifiche tracciate, testo nascosto. Come fonte cita la sezione o il titolo e il numero di paragrafo, o la tabella e la riga.
[EXCEL] Controlla tutti i fogli, compresi quelli nascosti, righe e colonne nascoste, commenti, celle unite, formule che non tornano con i valori mostrati. Cita le celle come foglio e cella (per esempio Listino C5).

CAPITOLATO. Il testo integrale è in ‹percorso completo del capitolato›: leggilo per intero, fa fede. Qui sotto una sintesi per partire:
‹definizioni›
‹voci e quantità annue: V1 … ; V2 … ; …›
‹requisiti minimi a pena di esclusione: R1 … ; R2 … ; …›
‹oneri compresi nel prezzo, divieto di supplementi e adeguamenti, revisione prezzi, tetto d'importo›
‹criteri di aggiudicazione: formula del prezzo e criteri di qualità con i punti›
‹clausola sulle condizioni in contrasto, penali, validità, durata›

COSA DEVI RICAVARE. Per ogni dato indica la FONTE: file, pagina (Word: sezione o paragrafo; Excel: foglio e cella) e la FRASE ESATTA copiata dal documento, tra virgolette, senza parafrasi.
1. Prezzi unitari di ogni voce (€, IVA esclusa). Se l'offerta usa unità diverse (a collo, a kg, a km, a tratta), riconducile all'unità del capitolato e spiega la conversione e le ipotesi.
2. Importo annuo: quello DICHIARATO dall'offerente, se c'è, e quello RICALCOLATO da te = somma di prezzo × quantità del capitolato. Segnala ogni differenza e da dove nasce (per esempio quantità cambiate dall'offerente).
3. Costi aggiuntivi che non sono nello schema d'offerta del capitolato (contributo carburante, minimi di fatturazione, supplementi, adeguamenti anticipati…). Stima l'impatto annuo se si può calcolare e dai l'importo annuo «effettivo» che ne risulta.
4. Requisiti minimi: per ognuno l'esito è «rispettato», «non rispettato», «non dichiarato» o «dubbio», con la motivazione e la fonte.
5. Condizioni e riserve: validità, durata, pagamenti, franchigie, esclusioni, limiti di responsabilità, condizioni generali richiamate o allegate, subaffidamenti. Per ognuna indica se contrasta con il capitolato, con quale articolo, e la gravità: «esclusione», «da chiarire» o «irrilevante».
6. Elementi utili al punteggio di qualità, criterio per criterio, ciascuno con la fonte. Non assegnare punti.
7. Ammissibilità secondo te: «ammessa», «esclusa» o «a rischio di esclusione», con le ragioni.

OUTPUT: scrivi UN file di testo, «‹chiave›.md», in ‹percorso completo della cartella «Lavoro della gara»›, con il formato che trovi in ‹percorso completo di formato-scheda.md›. Non scrivere a nessun fornitore e non modificare i file della gara. Non inventare: se un dato manca scrivi «non dichiarato». Alla fine rispondi con un riassunto di dieci righe: prezzi, importo ricalcolato, requisiti non rispettati, riserve gravi, ammissibilità.
