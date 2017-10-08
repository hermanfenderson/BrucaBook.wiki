Scelte architetturali generali:  

Firebase come backend generale. Se servirà userò qualche funzione specifica di google cloud. Per certo utilizzo le google cloud function native in firebase per gestire azioni server-side. Utilizzo queste azioni MASSIVAMENTE per tutto ciò che non è collegato a una diretta interazione utente.  
Per esempio, tutta la gestione del magazzino è server-side. Dovrò probabilmente gestirla.

Il framework per le view è ovviamente react. Lo stato è persistito con redux. Ho deciso di non usare ducks. Il codice è organizzato per "scenes" che sono quello che si vede nel riquadro centrale della app. Essa è pensata per essere sempre tutta nella viewport. Questo mi richiede di fare calcoli sugli elementi tabellari che tenderò a mettere in fondo nella pagina.  
Il framework "ui" è semantic-ui (mi piace esteticamente ed è ben documentato).  


 