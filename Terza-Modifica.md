# Terza Modifica
La terza è stata apportata al server.

Il server, dopo aver ricevuto dieci messaggi ed averli memorizzati nella LinkedList, li riinvia al client che ne fa la stampa dopo aver fatto il login con il proprio username.

Il codice che ho implemantato è : 


`for(int i=0; i<last10.size(); i++){`


`answer = new DatagramPacket(last10.get(i).getBytes(),last10.get(i).getBytes().length,client.addr,client.port);`


`socket.send(answer);}`

Dopo ho inserito un controllo per verificare se la mia linkedList fosse piena o meno : 




              if(last10.size()<10){
                 last10.add(message);
                 }else{
                    last10.removeLast();
                    last10.addFirst(message);
                }

 