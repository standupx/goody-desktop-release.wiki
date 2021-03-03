# Release v1.4.9

## Novità
- Aggiunta modalità reso Ecommerce("Documento di reso"/"R) e cambio merce da POS, fiscale e non fiscale, affinché le statistiche di vendita siano corrette, e mantenere uno standard del processo di vendita e reso (senza passare da DDT ricevuto come consigliato fino a ora).
- Migliorata gestione della memoria in varie parti del programma, rendendo il programma meno gravoso per il pc, e aumentando la velocità fino a cinque volte più veloce, su molte delle operazioni esistenti. Es. calcolo giacenze, caricamento documenti, caricamento movimenti di magazzino.
- In POS il caricamento delle fatture e note di credito è stato ottimizzato per caricare solo quella creata, velocizzando l'operazione.
- Lista articoli ottimizzata per un numero elevato di elementi con caricamento asincrono.
- Selezione articoli ottimizzata per un numero elevato di elementi con caricamento asincrono.
- Aggiunta possibilità di inserire caratteri speciali nei codici delle anagrafiche senza causare problemi. Esempio: "*][!?$%".

## Bug risolti

- Inserimento nuovo articolo in inventario creava un doppione per ogni salvataggio.
- La funzione "Inserisci articoli a zero" in inventario non funzionava.
- Salvare un documento (ddt,doc. magazzino) proveniente da un altro Store, lo spostava sullo store dove era fatta l'operazione.
- Importazione DDT di carico non funzionava correttamente non caricando le giacenze.
- In POS dopo aver creato il cliente, quest'ultimo non veniva selezionato automaticamente come in precedenza.
- Cancellazione e salvataggio degli articoli resi più usabili.
- Modifica e inserimento di un Movimento di magazzino da sezione "Movimenti" non riportava correttamente i valori.