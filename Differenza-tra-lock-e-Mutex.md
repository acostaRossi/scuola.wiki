# Differenza tra lock e Mutex

In molti casi è preferibile utilizzare lock al posto di Mutex per sincronizzare l’accesso a una risorsa condivisa, soprattutto in applicazioni C# che girano in ambiente .NET.

La parola chiave lock è più semplice da usare, ha meno overhead rispetto a Mutex ed è più efficiente per sincronizzare thread all'interno dello stesso processo.

**lock**: È un’implementazione più leggera e veloce rispetto a Mutex, progettata per la sincronizzazione tra thread all'interno dello stesso processo. Non richiede chiamate di sistema e lavora esclusivamente a livello di applicazione.


**Mutex**: Può essere utilizzato per sincronizzare thread tra processi diversi. È più costoso in termini di prestazioni perché richiede chiamate al sistema operativo, ma è utile quando hai bisogno di sincronizzazione cross-process.