Con questa attività di laboratorio imparerai ad installare un web server Nginx, il database MySQL e il CMS WordPress in locale, configurare un virtual host per **[www.miocognomeenome.com](http://www.miocognomeenome.com/)**, e aggiungere un certificato SSL con Let's Encrypt.

---
### **Pre Requisiti**
Raspberry Pi

### **1. Installazione del Web Server Nginx**

#### **1.1. Aggiorna il sistema**
```bash
sudo apt update
sudo apt upgrade -y
```

#### **1.2. Installa Nginx**
```bash
sudo apt install nginx -y
```

#### **1.3. Verifica l'installazione**
Avvia Nginx:
```bash
sudo systemctl start nginx
sudo systemctl enable nginx
```
Controlla lo stato:
```bash
sudo systemctl status nginx
```
Apri il browser e vai su `http://localhost`. Dovresti vedere la pagina predefinita di Nginx.

---

### **2. Installazione del Database MySQL**

#### **2.1. Installa MySQL**
```bash
sudo apt install mysql-server -y
```

#### **2.2. Configura MySQL**
Metti in sicurezza l'installazione di MySQL:
```bash
sudo mysql_secure_installation
```
Segui le istruzioni per configurare una password per l'utente root e rimuovere configurazioni insicure.

#### **2.3. Crea il database e l'utente per WordPress**
Entra nella shell MySQL:
```bash
sudo mysql
```
Esegui i seguenti comandi:
```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wordpress_user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wordpress_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

### **3. Installazione di PHP**

#### **3.1. Installa PHP e le estensioni necessarie**
```bash
sudo apt install php-fpm php-mysql -y
```

---

### **4. Installazione di WordPress**

#### **4.1. Scarica WordPress**
Vai nella directory web predefinita di Nginx:
```bash
cd /var/www/html
sudo rm -rf *
```
Scarica WordPress:
```bash
wget https://wordpress.org/latest.tar.gz
tar -xvf latest.tar.gz
sudo mv wordpress/* .
sudo rm -rf wordpress latest.tar.gz
```

#### **4.2. Configura WordPress**
Crea un file di configurazione:
```bash
sudo cp wp-config-sample.php wp-config.php
```
Modifica il file:
```bash
sudo nano wp-config.php
```
Sostituisci le seguenti righe:
```php
define('DB_NAME', 'wordpress_db');
define('DB_USER', 'wordpress_user');
define('DB_PASSWORD', 'password');
define('DB_HOST', 'localhost');
```

Cambia i permessi della directory:
```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

---

### **5. Configurazione del Virtual Host**

#### **5.1. Crea un file di configurazione per il dominio**
Crea un nuovo file per il virtual host:
```bash
sudo nano /etc/nginx/sites-available/miocognomeenome
```
Aggiungi la seguente configurazione:
```nginx
server {
    listen 80;
    server_name www.miocognomeenome.com;

    root /var/www/html;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

#### **5.2. Abilita il virtual host**
Crea un link simbolico:
```bash
sudo ln -s /etc/nginx/sites-available/miocognomeenome /etc/nginx/sites-enabled/
```
Disabilita il sito predefinito:
```bash
sudo unlink /etc/nginx/sites-enabled/default
```

#### **5.3. Aggiorna il file `/etc/hosts`**
Aggiungi questa riga per testare in locale:
```bash
sudo nano /etc/hosts
```
Aggiungi:
```text
127.0.0.1 www.miocognomeenome.com
```

#### **5.4. Testa e riavvia Nginx**
Verifica la configurazione:
```bash
sudo nginx -t
```
Riavvia Nginx:
```bash
sudo systemctl restart nginx
```

---

### **6. Aggiunta di un Certificato SSL con Let's Encrypt**

#### **6.1. Installa Certbot**
```bash
sudo apt install certbot python3-certbot-nginx -y
```

#### **6.2. Richiedi il certificato SSL**
Esegui Certbot per configurare automaticamente Nginx:
```bash
sudo certbot --nginx -d www.miocognomeenome.com
```
Segui le istruzioni e accetta i Termini di Servizio.

#### **6.3. Testa il rinnovo automatico**
Esegui un rinnovo di prova:
```bash
sudo certbot renew --dry-run
```

---

### **7. Verifica Finale**
1. Apri il browser e visita:
   - **http://www.miocognomeenome.com/** (reindirizza a HTTPS).
   - **https://www.miocognomeenome.com/**.
2. Completa l'installazione di WordPress attraverso l'interfaccia grafica.

Ora il tuo ambiente WordPress è configurato in locale con supporto SSL! 🎉


### **Configurare Ngrok**

Segui questi passaggi per configurare **Ngrok** per esporre il servizio web del tuo Raspberry Pi al pubblico. **Ngrok** crea un tunnel sicuro, rendendo accessibile il tuo server locale tramite un URL pubblico.

---

### **1. Scarica e Installa Ngrok**

#### **1.1. Scarica Ngrok**
Vai sul sito ufficiale di Ngrok da Raspberry Pi (o scaricalo su un computer e trasferiscilo):
```bash
wget https://bin.equinox.io/c/bNyj1mQVY4c/ngrok-stable-linux-arm.zip
```

#### **1.2. Estrai Ngrok**
Estrai il file scaricato:
```bash
unzip ngrok-stable-linux-arm.zip
```

#### **1.3. Muovi Ngrok in una directory accessibile**
Sposta l'eseguibile in una directory come `/usr/local/bin`:
```bash
sudo mv ngrok /usr/local/bin/
```

---

### **2. Configura Ngrok**

#### **2.1. Autenticazione**
Per utilizzare Ngrok, devi registrarti sul sito ufficiale [[ngrok.com](https://ngrok.com/)](https://ngrok.com) e ottenere un **authtoken**.

Autentica Ngrok con il tuo token:
```bash
ngrok config add-authtoken <IL_TUO_AUTHTOKEN>
```

#### **2.2. Configura il tunneling**
Configura Ngrok per esporre il servizio web che gira su Nginx. Supponendo che il tuo Nginx ascolti sulla porta **80**, puoi avviare Ngrok con:
```bash
ngrok http 80
```

#### **2.3. Avvio**
Dopo aver eseguito il comando, Ngrok fornirà un URL pubblico simile a:
```text
https://abcd-1234-5678-90ef.ngrok.io
```
Puoi usare questo URL per accedere al tuo sito web pubblico.

---

### **3. Configurazione Avanzata di Ngrok**

Puoi configurare Ngrok per eseguire il tunneling automaticamente o configurarlo come un servizio.

#### **3.1. File di Configurazione**
Crea un file di configurazione per Ngrok:
```bash
nano ~/.ngrok2/ngrok.yml
```

Aggiungi le seguenti righe:
```yaml
authtoken: <IL_TUO_AUTHTOKEN>
tunnels:
  miowebserver:
    proto: http
    addr: 80
```

#### **3.2. Avvio Automatico**
Per avviare Ngrok automaticamente al boot del Raspberry Pi, crea un servizio systemd.

1. Crea un file di servizio:
```bash
sudo nano /etc/systemd/system/ngrok.service
```

2. Aggiungi la seguente configurazione:
```ini
[Unit]
Description=Ngrok Tunnel
After=network.target

[Service]
ExecStart=/usr/local/bin/ngrok start --all
Restart=always
User=pi
Group=pi

[Install]
WantedBy=multi-user.target
```

3. Abilita e avvia il servizio:
```bash
sudo systemctl enable ngrok
sudo systemctl start ngrok
```

---

### **4. Configura il Dominio Personalizzato (Facoltativo)**

Ngrok supporta l'uso di domini personalizzati, ma questa funzione richiede un account a pagamento. Se hai un dominio come **[www.miocognomeenome.com](http://www.miocognomeenome.com/)**, puoi configurarlo per puntare al tunnel di Ngrok.

#### **Passaggi**:
1. Acquista un account Ngrok con supporto per domini personalizzati.
2. Configura il DNS del tuo dominio per puntare a **Ngrok** usando un record CNAME verso il tuo subdomain di Ngrok (ad esempio, `abcd.ngrok.io`).

---

### **5. Verifica il Setup**

1. Accedi all'URL fornito da Ngrok (ad esempio, `https://abcd-1234-5678-90ef.ngrok.io`) per vedere il tuo sito WordPress.
2. Verifica che il tunnel sia attivo:
   ```bash
   ngrok status
   ```

Ora il tuo servizio web è accessibile pubblicamente tramite Ngrok! 🎉