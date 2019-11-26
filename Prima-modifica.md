### Prima Modifica
La prima modifica che ho apportato al progetto è stata l'implementazione nel clientUDP dell'inserimento di un username.
Per implementare l'inserimento dell'username ho creato una nuova variabile chiamata "nomeUtente" tramite uno scanner, ho assegnato alla variabile, l'username che inserisco da tastiera. Creo inoltre una nuova variabile chiamata "messaggioFinale" che mi permette di visualizzare il nome utente e il messaggio inserito : 

`String messaggioFinale ;`

`System.out.println("Inserisci uno username : ");`

`nomeUtente = tastiera.nextLine();`

`messaggioFinale="username: "+nomeUtente+" messaggio: "+messaggio;`