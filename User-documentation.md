# Introduzione
Il progetto riguarda la progettazione e implementazione di un’interfaccia web che permette di visualizzare, per un certo insieme di infografiche, la loro qualità percepita, lungo le dimensioni di bellezza, informatività, intuitività e chiarezza, sulla base delle percezioni raccolte in uno studio multi-utente condotto all'interno delle attività di ricerca del progetto "Il Valore Sociale degli Open Data" promosso da Regione Lombardia.

# Primo Tab: “Infografica”

Attraverso questo tab l’utente può vedere l’embed della visualizzazione prodotta con Tableau Public proposta agli utenti coinvolti nell’indagine. 

![](https://media.giphy.com/media/3ohc1eQE6bmvPvBPBm/giphy.gif)

# Secondo Tab: “Distribuzione delle risposte”

Attraverso questo tab l’utente può vedere ed esplorare la distribuzione delle risposte per tutte le dimensioni prese in considerazione. Il modello visivo scelto è stato quello del box plot sovrapposto a un violin plot.
Ogni violin plot rappresenta il numero di risposte su una scala discreta da 1 a 6 per ogni dimensione (utilità, intuitività, chiarezza, informatività, bellezza, valore complessivo). Attraverso l’interazione si possono avere dei dettagli relativi ai quartili, la media e la mediana relativa alla distribuzione dei valori per ogni dimensione. 

![](https://media.giphy.com/media/xULW8yIe1v7TqxEboQ/giphy.gif)

# Terzo Tab: “Correlazione fra le risposte”

Attraverso questo tab l’utente può vedere ed esplorare la correlazione fra due dimensioni attraverso una matrice configurabile dall’utente stesso. Nella parte superiore sono presenti due dropdown menu che permettono di scegliere quale dimensione del dataset si vuole mostrare sull’asse X e Y. La matrice permette di mostrare la correlazione fra le dimensioni attraverso dei cerchi la cui area è proporzionale al numero di risposte. A destra del dropdown è possibile vedere il coefficiente R2  fra le due dimensioni.

![](https://media.giphy.com/media/3o752dILKbWNBzRfDG/giphy.gif)

# I Filtri

Le due visualizzazioni presenti nel secondo e nel terzo tab sono filtrabili attraverso un pannello di controllo posto a destra. Attraverso questo pannello l’utente può filtrare le risposte in base all’età dell’utente, il tipo di dispositivo utilizzato durante l’indagine e il genere. I filtri funzionano attraverso una logica AND e possono essere selezionati più filtri contemporaneamente (es: tutte le risposte di utenti maschi, con meno di 21 anni con tablet).

![](https://media.giphy.com/media/xULW8s3WYYUsgQuX3a/giphy.gif)




