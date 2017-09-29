Lavoro su diverse liste di magazzino
Magazzino (lista di libri alla data): è un elenco di totali. 

Per ogni EAN mi dice quanti oggetti ho. 

Può andare in negativo (se ho più uscite degli ingressi registrati). Eventualmente potrò creare dei subtotali per distinguere gli assoluti dai depositi. 

Totalizzo anche i valori a magazzino (in modo da rendere possibile il calcolo dei valori in gioco). 

Se voglio consentire un'analisi più dettagliata in effetti forse devo gestire i singoli oggetti.....
Vediamo come potrei procedere...

LOG
Supponiamo di creare un unico "log" che registra tutte le modifiche corrispondenti a entrate e uscite di libri in magazzino. 

Ogni ingresso o uscita ha un suo "timestamp" che corrisponde a inserimenti in una tabella di entrata (bolle, resecliente, inventario) oppure una tabella di uscita (vendite, rese, inventario). Per ogni riga riporto tutte le informazioni rilevanti (prezzo di vendita, prezzo di acquisto, ecc...) e il riferimento al documento di origine (chiave).

Per il momento supponiamo di non consentire modifiche in quei documenti (aggiornamenti o cancellazioni).
Con un registro del genere, il magazzino può essere creato in qualsiasi momento scorrendo il nastro di tutti gli inserimenti in ingresso e in uscita. Si tratta solo di fare delle somme. 

Elemento aperto la determinazione del valore del magazzino. Criterio di magazzino FIFO. Non mi interessa legare un reso esattamente all'ordine a cui si riferisce (è del tutto sterile).

 A questo punto il prezzo che attribuisco a un oggetto in uscita è quello del primo oggetto che mi risulta essere ancora in magazzino a un determinato momento


Codice 1

Item_Ingresso Rif_Bolla Prezzo 1 timestamp_ingresso timestamp_uscita [viene aggiornato al momento di una uscita]

Item_Ingresso  Rif_Bolla Prezzo 2

Item_Ingresso  Rif_Bolla Prezzo 3


Item_Uscita  Rif Vendita Prezzo_di_vendita (determino con criterio FIFO: il prezzo di acquisto, il timestamp di ingresso, il riferimento item_ingresso). Se non trovo un Item_ingresso disponibile lo metto a "orfano". Quando entra un item in ingresso... se ci sono orfani li sano subito togliendo l'orfano mettendo il timestamp in ingresso pari al timestamp in uscita. 


In questo modo in un determinato istante mi basta fare somme e costruire il magazzino integralmente. Inoltre filtrando i timestamp posso anche costruire il magazzino in qualsiasi momento indietro nel tempo. 


Vediamo come funzionerebbe una cancellazione (un aggiornamento è una cancellazione seguita da un inserimento... ma alla data iniziale del documento... quindi il log magazzino non è ordinato cronologicamente).


Se cancello un item in ingresso... devo cercare un padre oppure mettere orfano un corrispondente item in uscita. 


Ognuna di queste azioni genera un effetto differenziale sul magazzino (in questo modo posso calcolarlo per differenza anzichè ricalcolandolo integralmente). Questo dipende molto dal costo computazionale. Anche una libreria che abbia visto passare migliaia di copie del medesimo volume potrebbe avere un costo computazionale molto modesto nel calcolare INTEGRALMENTE. Sicuramente mi metto nella logica del calcolo integrale.





StoricoMagazzino 

INTERA MODALITA' DI LAVORO SUPERATA...
Se cancello una riga con segno + (oggetto1, stato1, Bolla1) che genererebbe un orfano (perchè c'e' una riga con segno - a seguire su quell'oggetto)... la mia strategia dovrebbe essere di cercare una riga con segno + che NON genererebbe un orfano in un altro oggetto (oggetto2, stato2, Bolla2).
Se la trovo... dovrei cercare di cancellare questa riga con segno + anzichè quella che genera l'orfano.
Per farlo devo invertire i due oggetti nelle rispettive righe bolla...   
1. Prendo oggetto1 e metto i dati di stato2 al posto di quelli stato1. Aggiorno coerentemente i dati dell'oggetto in se. Collego bolla2 a oggetto1.  
2. Prendo oggetto2 e lo considero collegato a bolla1. Considerato che sto per cancellare quella riga... elimino stato2 (questo non genera orfani) e cambio i dati di oggetto2 come se non avesse mai avuto un ingresso +. In moltissimi casi finiro' per cancellarlo del tutto (se non ci sono ordini ad esso collegato). In bolla1 cancello a questo punto serenamente la riga.  



