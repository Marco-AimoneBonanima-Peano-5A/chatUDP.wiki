Quando si avvia la ChatUDPclient si connette alla porta di un server tramite un indirizzo IP; dopo che avvenuta la connessione il client si mette in ascolto per ricevere i messaggi inviati da altri client al server;
il collegamento al server avviene tramite un indirizzo ip, ed il numero della porta corrispondente. 
Insieme al Client vengono lanciati anche altri due codici che servono per poter ricevere ed inviare i vari messaggi (ReceveFromServerAndPrint, SendUserInputToServer).
Per ricevere i messaggi si sfrutta un DatagramPacket che da la possibilità di inviare i messaggi perché al suo interno ha un buffer di byte;
mentre il datagramSocket lo si usa per ricevere i messaggi dai vari server/client.
