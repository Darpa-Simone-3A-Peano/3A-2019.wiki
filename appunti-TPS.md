TPS
Principi e teorie dell’informazione
Classificazione e strutturamento dei sistemi operativi
Interfaccia testuale di un sistema operativo
Significato di HTML/CSS
Intelligenza artificiale
I calcolatori
Informazione: tutto ciò che possiede un significato per l’uomo, come un’idea o una notizia che può servire nell’immediato o in un momento futuro File: informazione che è stata codificata in un linguaggio binario ed è memorizzata all’interno della memoria del P.C. tramite desktop o “dentro” le cartelle (Folder/Directory). Rappresentazione ad albero rovesciato Cartella (root) sotto cartella (rami) file (foglie) La testata del file, dove si trova un file dentro la cartella, si chiama Header L’hard disk carica sulla ram le informazioni del programma e la ram le comunica alla cpu File System: organizza i file della memoria di massa, ad albero rovesciato

Linux
Caratteristiche: -È un sistema operativo multi-processing (multi-processo, può eseguire più programmi contemporanaemente).

-multi-user(multi utente, utenti differenti possono accederci ed usare la propria area) gli admin, o comunemente chiamati root, possono cambiare interamente il sistema, eliminando o cambiando le configurazioni a tal punto da rovinare il sistema stesso.

-tramite il terminale possiamo accedere alla shell (interprete dei comandi)

Terminale
Il segno $ corrisponde al puntatore comandi: sudo= per eseguire comandi da amministratore

chmod= cambia percorso file

rm= remove/delete

mkdir=crea cartella

apt install htop

htop= mostra processi in esecuzione

swap: è un’estensione della memoria RAM

pid= processo in esecuzione

pwd= percorso cartella lavoro (path word directory)

ls= lista contenuto della cartella/ specificata

ls -l= da più informazioni (drw=cartella,leggi,scrivi)

cd= change directory

echo> stampa su schermo

top= mostra processi attivi

cat= legge ciò che c’è scritto nel file

man= manuale

exit=esce da ruolo

cp=copia

mv= move

clear=cancella schermo

shell script nano= per creare un file sh e editarlo source=per eseguirlo esistono 2 tipi di comandi: -interni(help) -esterni

Ciclo for(guardare file script.sh e nome.sh) Esempi:

1)for nome [in Parole]; do ….; done (la graffa è una pura convenzione)

2)For NOME in Bianchi Rossi Verdi do echo $nome //il dollaro è per dare il comando done

Comando ifconfig

mostra le informazioni di rete del computer

comando ping "indirizzo IP"

fa vedere i pacchetti dati inviati

comando N(et)C(at)

crea un collegamento client(serve ad "ascoltare" quanti client si vogliono collegare) e server per creare una comunicazioni tra 2 pc
comando nc -l -p "indirizzo porta"

per fare da stanza ad un utente, il comando "-l" manda in ascolto per una connessione in arrivo, -p per la porta(indirizza un pacchetto ad un altro tramite la ricerca del programma)
comando sudo su apt install figlet

installa il programma figlet per le figure
comando figlet "qualsiasi cosa"

crea una figura della parola inserita

comando figlet ciao|nc IP port

manda la figura designata della parola "ciao" se l'altro utente ha creato la stanza