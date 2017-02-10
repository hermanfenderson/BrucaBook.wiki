Se cancello una riga con segno + (oggetto1, stato1, Bolla1) che genererebbe un orfano (perchè c'e' una riga con segno - a seguire su quell'oggetto)... la mia strategia dovrebbe essere di cercare una riga con segno + che NON genererebbe un orfano in un altro oggetto (oggetto2, stato2, Bolla2).
Se la trovo... dovrei cercare di cancellare questa riga con segno + anzichè quella che genera l'orfano.
Per farlo devo invertire i due oggetti nelle rispettive righe bolla...   
1. Prendo oggetto1 e metto i dati di stato2 al posto di quelli stato1. Aggiorno coerentemente i dati dell'oggetto in se. Collego bolla2 a oggetto1.  
2. Prendo oggetto2 e lo considero collegato a bolla1. Considerato che sto per cancellare quella riga... elimino stato2 (questo non genera orfani) e cambio i dati di oggetto2 come se non avesse mai avuto un ingresso +. In moltissimi casi finiro' per cancellarlo del tutto (se non ci sono ordini ad esso collegato). In bolla1 cancello a questo punto serenamente la riga.  



