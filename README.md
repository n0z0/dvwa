# dvwa
DVWA Setup



Oke, kita bikin DVWA jalan di Ubuntu 24.04 (saya anggap “245.04” itu typo ya 😄) pakai **nginx + PHP-FPM + MariaDB/MySQL**. DVWA aslinya biasanya didemo pakai Apache, tapi pakai nginx bisa banget, cuma ada beberapa beda di config-nya.

Di bawah ini urutan lengkapnya.

---

## 1. Update & install paket yang dibutuhkan

```bash
sudo apt update
sudo apt install nginx mariadb-server mariadb-client \
  php-fpm php-mysql php-gd php-xml php-mbstring php-zip php-curl git
```

> Kalau mau pakai MySQL bukan MariaDB juga bisa, tapi di Ubuntu biasanya MariaDB.

Cek PHP-FPM jalan:

```bash
systemctl status php8.3-fpm
```

(versi bisa aja beda, kalau di 24.04 biasanya 8.3)

---

## 2. Siapkan database untuk DVWA

Masuk ke MariaDB:

```bash
sudo mysql
```

Lalu buat DB dan user:

```sql
CREATE DATABASE dvwa;
CREATE USER 'dvwauser'@'localhost' IDENTIFIED BY 'passwordku123';
GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwauser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Ganti passwordnya sesuai selera.

---

## 3. Download DVWA ke folder web

Saya taruh di `/var/www/dvwa`:

```bash
cd /var/www
sudo git clone https://github.com/digininja/DVWA.git dvwa
sudo chown -R www-data:www-data /var/www/dvwa
sudo chmod -R 755 /var/www/dvwa
```

---

## 4. Konfigurasi DVWA

Masuk folder config:

```bash
cd /var/www/dvwa/config
sudo cp config.inc.php.dist config.inc.php
sudo nano config.inc.php
```

Ubah bagian database supaya cocok dengan yang tadi:

```php
$_DVWA = array();
$_DVWA[ 'db_server' ]   = '127.0.0.1';
$_DVWA[ 'db_database' ] = 'dvwa';
$_DVWA[ 'db_user' ]     = 'dvwauser';
$_DVWA[ 'db_password' ] = 'passwordku123';
```

Sekalian kalau mau, set security level default di bawahnya nanti.

---

## 5. Konfigurasi nginx server block

Bikin file baru:

```bash
sudo nano /etc/nginx/sites-available/dvwa
```

Isi:

```nginx
server {
    listen 80;
    server_name _;  # atau domain kamu

    root /var/www/dvwa;
    index index.php index.html;

    # DVWA kadang pakai file di subdir
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # PHP-FPM
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;  # sesuaikan versi PHP
    }

    location ~* \.(jpg|jpeg|png|gif|css|js|ico)$ {
        expires max;
        log_not_found off;
    }
}
```

Aktifkan:

```bash
sudo ln -s /etc/nginx/sites-available/dvwa /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Kalau `nginx -t` error di jalur socket PHP, cek nama socket-nya:

```bash
ls /run/php/
```

dan ganti di `fastcgi_pass`.

---

## 6. Sesuaikan PHP untuk DVWA

DVWA suka minta:

* `allow_url_fopen = On`
* `allow_url_include = On` (untuk beberapa fitur “vulnerable”)
* `display_errors = On` (opsional, buat lab)

Edit:

```bash
sudo nano /etc/php/8.3/fpm/php.ini
```

Cari dan ubah:

```ini
allow_url_fopen = On
allow_url_include = On
```

Simpan lalu restart PHP-FPM:

```bash
sudo systemctl restart php8.3-fpm
```

Kalau versi beda, ganti 8.3.

---

## 7. Set permission untuk `hackable/uploads` dan `external`

DVWA butuh write:

```bash
sudo chown -R www-data:www-data /var/www/dvwa/hackable/uploads
sudo chown -R www-data:www-data /var/www/dvwa/external
sudo chmod -R 775 /var/www/dvwa/hackable/uploads
```

Kadang juga `./config` dan `./logs` butuh write, jadi amanin aja:

```bash
sudo chown -R www-data:www-data /var/www/dvwa/config /var/www/dvwa/logs
```

---

## 8. Jalankan DVWA dari browser

Buka di browser:

```text
http://IP_UBUNTU_KAMU/
```

atau kalau nggak pakai index, ke:

```text
http://IP_UBUNTU_KAMU/setup.php
```

DVWA bakal nunjukin halaman **Setup** → klik “Create / Reset Database”.

Kalau semua OK, login default:

* **user**: `admin`
* **password**: `password`

---

## 9. Matikan proteksi kalau “token” atau “captcha” error

Kadang di Ubuntu modern ada modul PHP yang beda, tapi umumnya aman.

---

## 10. Catatan keamanan

DVWA memang *sengaja* vulnerable, jadi:

* Jangan taruh di server yang bisa diakses publik tanpa proteksi.
* Boleh batasi hanya LAN di nginx:

  ```nginx
  allow 192.168.0.0/16;
  deny all;
  ```

  di dalam `server { ... }` atau `location / { ... }`.

---

certbot untuk menggenerate SSL
