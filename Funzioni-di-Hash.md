# Cos'è una Funzione di Hash?

Una **funzione di hash** è un algoritmo che prende in input un dato di **dimensione variabile** (ad esempio, una stringa, un file, o qualsiasi altro tipo di dato) e restituisce un **valore di lunghezza fissa**, chiamato **hash** o **digest**. Questo valore di hash è tipicamente una **stringa alfanumerica** (o un numero) che rappresenta in modo univoco il contenuto dell'input fornito. Le funzioni di hash sono ampiamente utilizzate in **sicurezza informatica**, **strutture dati**, **verifica di integrità** e molti altri ambiti.

Ecco alcune delle principali caratteristiche e applicazioni delle funzioni di hash:

## Caratteristiche di una Funzione di Hash
1. **Deterministica**:
   - La funzione di hash è **deterministica**, il che significa che ogni volta che inserisci lo stesso input, otterrai sempre lo stesso valore di hash.
  
2. **Output di Lunghezza Fissa**:
   - Indipendentemente dalla dimensione dell'input, una funzione di hash restituisce un **output di lunghezza fissa**. Ad esempio, l'algoritmo **SHA-256** produce sempre un hash di 256 bit, indipendentemente dalla dimensione dell'input.

3. **Pre-Immagine Resistente**:
   - Data una funzione hash, dovrebbe essere **computazionalmente difficile** risalire all'input a partire dall'output (l'hash). Questa proprietà è importante per garantire la **sicurezza** di dati sensibili.

4. **Collision Resistant**:
   - Le funzioni di hash ben progettate sono **resistenti alle collisioni**, ovvero è difficile trovare due input diversi che producano lo stesso hash. Questo è fondamentale per la sicurezza, specialmente negli algoritmi crittografici.

5. **Uniforme e Dispersiva**:
   - Una buona funzione di hash **distribuisce** gli hash in maniera uniforme nello spazio disponibile, riducendo la probabilità di collisioni.

## Applicazioni delle Funzioni di Hash
1. **Sicurezza Informatica (Crittografia)**
   - Le funzioni di hash sono comunemente usate per proteggere le **password**. Quando un utente inserisce la sua password, il sistema non memorizza la password in chiaro, ma piuttosto ne memorizza l'hash.
   - Algoritmi come **SHA-256**, **SHA-512**, **PBKDF2** e **Argon2** sono utilizzati per l'hashing delle password.

2. **Integrità dei Dati**
   - Le funzioni di hash vengono utilizzate per verificare che i dati non siano stati alterati. Quando si scarica un file, spesso si verifica l'integrità del file confrontando il valore di hash calcolato localmente con quello fornito dall'autore.
   - Ad esempio, gli algoritmi **MD5** e **SHA-1** erano molto utilizzati per calcolare **checksum** per verificare l'integrità dei file, ma a causa delle vulnerabilità sono stati sostituiti da algoritmi più sicuri.

3. **Strutture Dati (Hash Table)**
   - Le **tabelle hash** o **hash map** sono strutture dati che utilizzano una funzione di hash per mappare una chiave a un valore. In C#, il metodo **`GetHashCode()`** viene utilizzato per generare il valore hash di un oggetto che può essere utilizzato come chiave in strutture come **`Dictionary`** o **`HashSet`**.

4. **Firme Digitali**
   - Le funzioni di hash vengono utilizzate per generare un **digest** del messaggio che viene poi firmato con una **chiave privata** per garantire sia l'integrità del messaggio che l'autenticità del mittente.

5. **Blockchain**
   - Le blockchain, come quella di **Bitcoin**, utilizzano funzioni di hash per creare il **collegamento** tra i blocchi della catena. Ogni blocco contiene l'hash del blocco precedente, garantendo l'integrità della catena nel suo complesso.

## Esempio di Funzione di Hash
Supponiamo di avere il seguente testo come input:

```
Hello, World!
```

Se utilizziamo l'algoritmo di hash **SHA-256** su questo testo, otterremo un hash simile a questo:

```
a591a6d40bf420404a011733cfb7b190d62c65bf0bcda32b53dc06ce8ef7a957
```

Indipendentemente dal numero di volte in cui utilizziamo lo stesso input, l'hash sarà sempre identico, ed è impossibile ottenere il contenuto originale a partire da questo hash (senza utilizzare attacchi crittografici).

## Principali Algoritmi di Hash
1. **MD5**:
   - Genera un hash a 128 bit.
   - **Vulnerabile** agli attacchi di collisione, non è raccomandato per applicazioni sicure.

2. **SHA-1**:
   - Genera un hash a 160 bit.
   - Anch'esso **non sicuro** per applicazioni crittografiche a causa delle vulnerabilità scoperte nel tempo.

3. **SHA-2 Family (SHA-256, SHA-384, SHA-512)**:
   - Generano hash rispettivamente a **256 bit**, **384 bit**, e **512 bit**.
   - **Raccomandati** per la sicurezza moderna.

4. **SHA-3**:
   - Successore di **SHA-2**, offre livelli di sicurezza simili, ma è basato su un **design diverso** e garantisce una sicurezza più robusta contro alcune tipologie di attacchi.

5. **Argon2**:
   - Algoritmo moderno progettato per l'hashing delle password. Offre una resistenza maggiore agli attacchi basati su **GPU** ed è vincitore del concorso **Password Hashing Competition (PHC)**.

## Hash vs. Crittografia
- **Hashing**:
  - **Unidirezionale**: Una volta generato un hash, non puoi ottenere l'input originale.
  - Utilizzato per scopi come la verifica dell'integrità dei dati e la protezione delle password.
  
- **Crittografia**:
  - **Bidirezionale**: I dati crittografati possono essere **decrittati** con la chiave appropriata.
  - Utilizzato per proteggere la confidenzialità dei dati durante la trasmissione o l'archiviazione.

## Collisioni e Vulnerabilità
Una **collisione** si verifica quando due input diversi producono lo **stesso hash**. Per una funzione di hash ideale, questo dovrebbe essere **computazionalmente improbabile**, ma alcuni algoritmi come **MD5** e **SHA-1** sono stati trovati vulnerabili a collisioni, il che li rende inadeguati per molte applicazioni critiche.

## Conclusione
Le **funzioni di hash** sono strumenti potenti utilizzati per molteplici scopi, dalla sicurezza delle password, alla verifica dell'integrità dei dati, alla gestione delle collezioni di dati. Una funzione di hash deve essere **veloce**, **deterministica**, e garantire una buona **distribuzione** dei valori per evitare collisioni. La scelta dell'algoritmo giusto dipende dalle esigenze specifiche: per la sicurezza moderna, gli algoritmi come **SHA-256** o **Argon2** sono altamente raccomandati.



# Funzioni di Hash in C#

In **C#**, ci sono diverse funzioni di hash disponibili che puoi utilizzare per generare hash in vari contesti, come la **gestione delle collezioni**, la **sicurezza** (hash delle password, firme digitali), e la **validazione dei dati** (checksum). Le funzioni di hash in C# sono fornite principalmente dal **namespace `System.Security.Cryptography`**, che offre una vasta gamma di algoritmi di hash sicuri, oltre a funzioni hash più semplici utilizzate in collezioni come **`Dictionary`**. Di seguito, vediamo le principali funzioni di hash che puoi trovare in C#:

## 1. Funzioni di Hash Criptografiche (`System.Security.Cryptography`)

Le funzioni di hash **criptografiche** sono utilizzate per applicazioni che richiedono la **sicurezza** dei dati, come il calcolo delle firme digitali, l'hashing delle password e la verifica dell'integrità.

### a. MD5 (`MD5`)

- **Namespace**: `System.Security.Cryptography`
- **Uso**: L'algoritmo **MD5** genera un hash a **128 bit** (16 byte). Non è considerato sicuro per applicazioni crittografiche, poiché è vulnerabile agli **attacchi di collisione**.
- **Utilizzo**:
  ```csharp
  using System.Security.Cryptography;
  using System.Text;

  string input = "Hello, World!";
  using (MD5 md5 = MD5.Create())
  {
      byte[] inputBytes = Encoding.UTF8.GetBytes(input);
      byte[] hashBytes = md5.ComputeHash(inputBytes);
      string hash = BitConverter.ToString(hashBytes).Replace("-", "").ToLower();
      Console.WriteLine($"MD5 Hash: {hash}");
  }
  ```
- **Note**: MD5 è utilizzato principalmente per checksum, ma non è sicuro per la sicurezza crittografica.

### b. SHA-1 (`SHA1`)

- **Namespace**: `System.Security.Cryptography`
- **Uso**: **SHA-1** genera un hash a **160 bit** (20 byte). Sebbene sia più sicuro di MD5, non è più considerato sicuro per la maggior parte delle applicazioni crittografiche poiché è vulnerabile agli **attacchi di collisione**.
- **Utilizzo**:
  ```csharp
  using (SHA1 sha1 = SHA1.Create())
  {
      byte[] inputBytes = Encoding.UTF8.GetBytes(input);
      byte[] hashBytes = sha1.ComputeHash(inputBytes);
      string hash = BitConverter.ToString(hashBytes).Replace("-", "").ToLower();
      Console.WriteLine($"SHA-1 Hash: {hash}");
  }
  ```
- **Note**: SHA-1 non è più raccomandato per la sicurezza a causa delle sue vulnerabilità.

### c. SHA-2 Family (`SHA256`, `SHA384`, `SHA512`)

- **Namespace**: `System.Security.Cryptography`
- **Uso**: **SHA-256**, **SHA-384**, e **SHA-512** sono algoritmi della famiglia **SHA-2**, e sono raccomandati per la sicurezza moderna. Questi algoritmi generano rispettivamente hash a **256 bit**, **384 bit**, e **512 bit**.
- **Utilizzo di SHA-256**:
  ```csharp
  using (SHA256 sha256 = SHA256.Create())
  {
      byte[] inputBytes = Encoding.UTF8.GetBytes(input);
      byte[] hashBytes = sha256.ComputeHash(inputBytes);
      string hash = BitConverter.ToString(hashBytes).Replace("-", "").ToLower();
      Console.WriteLine($"SHA-256 Hash: {hash}");
  }
  ```
- **Note**: **SHA-256** è uno degli algoritmi più utilizzati per applicazioni sicure, come l'hashing delle password e la firma dei certificati.

### d. HMAC (Hash-based Message Authentication Code)

- **Namespace**: `System.Security.Cryptography`
- **Uso**: Gli algoritmi **HMAC** utilizzano una combinazione di una chiave segreta e un algoritmo di hash per fornire un hash autenticato. HMAC può essere combinato con **SHA256**, **SHA1**, ecc.
- **Utilizzo di `HMACSHA256`**:
  ```csharp
  using (HMACSHA256 hmac = new HMACSHA256(Encoding.UTF8.GetBytes("secret-key")))
  {
      byte[] inputBytes = Encoding.UTF8.GetBytes(input);
      byte[] hashBytes = hmac.ComputeHash(inputBytes);
      string hash = BitConverter.ToString(hashBytes).Replace("-", "").ToLower();
      Console.WriteLine($"HMAC-SHA-256 Hash: {hash}");
  }
  ```
- **Note**: **HMAC** è spesso utilizzato per autenticare i messaggi.

## 2. Funzioni di Hash per Collezioni (`GetHashCode`)

La funzione **`GetHashCode()`** è presente in ogni oggetto .NET, incluso C#. Questa funzione restituisce un **valore hash** utilizzato principalmente in collezioni come **`Dictionary`**, **`HashSet`**, e altre che necessitano di gestire **valori univoci**.

- **Uso**: `GetHashCode()` fornisce un valore hash per identificare rapidamente un oggetto nelle collezioni.
- **Personalizzazione**: Puoi sovrascrivere `GetHashCode()` per personalizzare il calcolo dell'hash per una tua classe.

#### Esempio:
```csharp
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }

    public override int GetHashCode()
    {
        return Name.GetHashCode() ^ Age.GetHashCode();
    }
}
```
- **Note**: Quando sovrascrivi `GetHashCode()`, è buona pratica assicurarsi che due oggetti che sono **uguali** (`Equals()`) abbiano lo stesso hash.

## 3. CRC32 e Altri Algoritmi di Checksum

- **CRC32** è un algoritmo di checksum utilizzato per la verifica dell'integrità dei dati, non è nativamente supportato in `System.Security.Cryptography`, ma puoi trovare implementazioni open-source o librerie di terze parti che forniscono CRC32.
- **Uso**: CRC32 è principalmente usato per la **verifica dell'integrità**, come nei file compressi o nelle trasmissioni di rete.

#### Libreria di Terze Parti:
Puoi utilizzare librerie come **`Force.Crc32`** (disponibile su NuGet) per implementare **CRC32** in C#.

## 4. PBKDF2 (Password-Based Key Derivation Function 2)

- **Namespace**: `System.Security.Cryptography`
- **Uso**: **PBKDF2** viene utilizzato per il **deriving delle chiavi** e per la **protezione delle password**. Questo algoritmo aggiunge un **salt** e utilizza molte iterazioni dell'algoritmo hash per aumentare la sicurezza.
- **Utilizzo**:
  ```csharp
  using (Rfc2898DeriveBytes pbkdf2 = new Rfc2898DeriveBytes("password", 16, 10000))
  {
      byte[] key = pbkdf2.GetBytes(32);  // Deriva una chiave di 256 bit (32 byte)
      Console.WriteLine($"PBKDF2 Key: {BitConverter.ToString(key).Replace("-", "").ToLower()}");
  }
  ```
- **Note**: PBKDF2 è utilizzato per l'hashing sicuro delle password, come alternativa a SHA-256, rendendo il cracking della password molto più difficile grazie alle **iterazioni** multiple.

## 5. Argon2 (Supporto tramite Librerie di Terze Parti)

- **Descrizione**: **Argon2** è l'attuale vincitore del concorso **Password Hashing Competition** (PHC) e viene utilizzato per proteggere le password. Non è incluso nativamente in C#, ma puoi trovarlo in librerie di terze parti come **`Konscious.Security.Cryptography`** (disponibile su NuGet).
- **Uso**: Argon2 è più sicuro di PBKDF2, in quanto utilizza **memory hardening** per rendere difficile un attacco di forza bruta.

#### Esempio con `Konscious.Security.Cryptography`:
```csharp
using Konscious.Security.Cryptography;

var argon2 = new Argon2id(Encoding.UTF8.GetBytes("password"));
argon2.Salt = Encoding.UTF8.GetBytes("salt");
argon2.Iterations = 4;
argon2.MemorySize = 8192; // 8MB

byte[] hash = argon2.GetBytes(32);
Console.WriteLine($"Argon2 Hash: {BitConverter.ToString(hash).Replace("-", "").ToLower()}");
```
- **Note**: Argon2 è raccomandato per la sicurezza delle password grazie alla resistenza agli attacchi basati su GPU.

## Conclusione

C# offre una vasta gamma di funzioni di hash, ognuna con il proprio scopo e utilizzo:

- **MD5**, **SHA-1**: Algoritmi storici ma vulnerabili, usati principalmente per checksum e controllo di integrità.
- **SHA-256**, **SHA-384**, **SHA-512**: Algoritmi sicuri, ampiamente usati per hash criptografici.
- **HMAC**: Utilizzato per l'autenticazione dei messaggi.
- **GetHashCode()**: Usato per hash generici in collezioni e strutture dati.
- **PBKDF2**, **Argon2**: Algoritmi per la protezione delle password, con maggiore sicurezza contro gli attacchi di forza bruta.

La scelta del **giusto algoritmo di hash** dipende dal contesto: sicurezza, performance, verifica dell'integrità.
