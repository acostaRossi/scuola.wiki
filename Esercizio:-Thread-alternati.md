# Esercizio: Thread alternati

Crea due thread che stampano numeri alternativi.

Ad esempio, il primo thread stampa i numeri pari e il secondo i dispari.

Implementa la soluzione con i Thread e con i Task.

### Soluzioni con Thread
```C#
using System;
using System.Threading;

class Program
{
    static object lockObject = new object();
    static int counter = 0;
    static int maxCount = 20;

    static void Main(string[] args)
    {
        Thread evenThread = new Thread(PrintEvenNumbers);
        Thread oddThread = new Thread(PrintOddNumbers);

        evenThread.Start();
        oddThread.Start();

        evenThread.Join();
        oddThread.Join();
    }

    static void PrintEvenNumbers()
    {
        while (counter <= maxCount)
        {
            lock (lockObject)
            {
                if (counter % 2 == 0)
                {
                    Console.WriteLine($"Even Thread: {counter}");
                    counter++;
                }
            }
        }
    }

    static void PrintOddNumbers()
    {
        while (counter <= maxCount)
        {
            lock (lockObject)
            {
                if (counter % 2 != 0)
                {
                    Console.WriteLine($"Odd Thread: {counter}");
                    counter++;
                }
            }
        }
    }
}
```

### Soluzione con Task
```C#
using System;
using System.Threading.Tasks;

class Program
{
    static object lockObject = new object();
    static int counter = 0;
    static int maxCount = 20;

    static void Main(string[] args)
    {
        Task evenTask = Task.Run(() => PrintEvenNumbers());
        Task oddTask = Task.Run(() => PrintOddNumbers());

        Task.WaitAll(evenTask, oddTask);
    }

    static void PrintEvenNumbers()
    {
        while (counter <= maxCount)
        {
            lock (lockObject)
            {
                if (counter % 2 == 0)
                {
                    Console.WriteLine($"Even Task: {counter}");
                    counter++;
                }
            }
        }
    }

    static void PrintOddNumbers()
    {
        while (counter <= maxCount)
        {
            lock (lockObject)
            {
                if (counter % 2 != 0)
                {
                    Console.WriteLine($"Odd Task: {counter}");
                    counter++;
                }
            }
        }
    }
}
```


Variante:
Crea 2 thread che creano numeri alternati e li inseriscono in una Queue,
quando la coda è piena (stabilisci una capacità massima),
iniziano a svuotarla sempre in maniera alternata.
Stampa in console usando colori differenti per ogni Thread.
Implementa la soluzione con i Thread e con i Task.
