**Produttore** ed uno **Consumatore**, condividono un **buffer comune**, di dimensione fissata.

Compito del produttore è generare dati e depositarli nel buffer in continuo.

Contemporaneamente, il consumatore utilizzerà i dati prodotti, rimuovendoli di volta in volta dal buffer.

Il problema è assicurare che il produttore non elabori nuovi dati se il buffer è pieno, e che il consumatore non cerchi dati se il buffer è vuoto.

In altre parole, il produttore non può produrre un messaggio se il buffer è pieno, il consumatore non può prelevare messaggi se il buffer è vuoto.

Il buffer è una risorsa condivisa.

La soluzione per il produttore è sospendere la propria esecuzione se il buffer è pieno;

non appena il consumatore avrà prelevato un elemento dal buffer, esso "sveglierà" il produttore, che ricomincerà quindi a riempire il buffer. 

Allo stesso modo, il consumatore si sospenderà se il buffer è vuoto; non appena il produttore avrà scaricato dati nel buffer, risveglierà il consumatore.

La **race condition**, è un fenomeno che si presenta nei sistemi concorrenti quando, in presenza di una sequenza di thread o processi  multipli, il risultato finale dell'esecuzione dei processi dipende dalla temporizzazione o dalla sequenza con cui vengono eseguiti.

La **mutua esclusione**, garantisce che, quando la risorsa condivisa è occupata, nessun altro possa accedervi.


