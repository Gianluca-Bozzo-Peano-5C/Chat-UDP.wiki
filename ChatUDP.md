# Descrizione esperienza
L'obbiettivo di questa esperienza di  laboratorio è creare una chat formata da diversi client che comunicano tramite l'utilizzo di un server. I progetti da me utilizzati sono stati presi dal progetto del prof Palitto.
Il progetto iniziale è cosi strutturato:
Server formato dalle classi : ServerUDPEcho e UDPEcho;
Client formato dalle classi : ChatUDPClient,ReceiveFromServerAndPrint SendUserInputToServer;
# Socket
Un socket è l'insieme di un indirizzo IP e di una Porta.
# Progetto 
### Nel Server: 
Nel progetto creiamo un socket tramite la riga di codice "DatagramSocket nomeSocket = new DatagramSocket(numeroPorta)". In numero porta inseriamo la porta che vogliamo utilizzare.
Dopo di che creiamo  un datagram packetper per contenere i messaggi tramite il comando "DatagramPacket nomeDatagramPacket = new DatagramPacket(buffer, buffer.length)" passando il buffer come parmetro  per stabilirne la grandezza.
Per creare un buffer si  utilizza il seguente codice "byte[] b = new byte[8192]". Nella parentesi quadra si  inserisce la grandezza che vogliamo il nostro buffer assuma (la cifra massima è 8192). 


### Nel Client:
