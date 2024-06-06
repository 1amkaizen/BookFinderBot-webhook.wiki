# Cara menjalankan di lokal dengan ngrok

## 1. Menginstal ngrok

#### Untuk Windows:

1. Unduh ngrok dari [ngrok.com/download](https://ngrok.com/download).
2. Ekstrak file `ngrok.exe` ke direktori yang diinginkan.
3. Tambahkan ngrok ke PATH sistem Anda:
   - Cari "Environment Variables" di menu Start.
   - Klik "Environment Variables".
   - Di bagian "System Variables", cari variabel `Path` dan klik `Edit`.
   - Klik `New` dan tambahkan jalur ke direktori ngrok.

#### Untuk macOS:

1. Unduh ngrok dari [ngrok.com/download](https://ngrok.com/download).
2. Ekstrak file ZIP.
3. Pindahkan file ngrok ke `/usr/local/bin`:
   ```bash
   sudo mv ngrok /usr/local/bin
   ```

#### Untuk Linux:

1. Unduh ngrok dari [ngrok.com/download](https://ngrok.com/download).
2. Ekstrak file ZIP.
3. Pindahkan file ngrok ke `/usr/local/bin`:
   ```bash
   sudo mv ngrok /usr/local/bin
   ```

## 2. Login ke ngrok dan Mendapatkan Token

1. **Mendaftar atau Login ke Akun ngrok:**
   - Buka [ngrok.com](https://ngrok.com) di browser Anda.
   - Klik "Sign Up" untuk membuat akun baru atau "Login" jika Anda sudah memiliki akun.

2. **Mendapatkan Authtoken:**
   - Setelah login, Anda akan diarahkan ke dashboard ngrok.
   - Di dashboard, Anda akan melihat bagian "Your Authtoken".
   - Salin token yang tertera di sana.

3. **Mengonfigurasi ngrok dengan Authtoken:**
   - Buka terminal atau command prompt.
   - Jalankan perintah berikut untuk mengonfigurasi ngrok dengan token Anda:
     ```bash
     ngrok authtoken YOUR_AUTHTOKEN
     ```
   - Gantilah `YOUR_AUTHTOKEN` dengan token yang Anda salin dari dashboard ngrok.

## 3. Menjalankan bot

1. **Jalankan ngrok** untuk membuka tunnel ke port tempat server bot Anda berjalan (misalnya port 3000):
   ```bash
   ngrok http 3000

   ```
Gantilah `3000` dengan nomor port yang ingin Anda atur di file env.

```bash			
ngrok                                                                                                                                         (Ctrl+C to quit)
                                                                                                                                                              
Try our new Traffic Inspector: https://ngrok.com/r/ti                                                                                                         
                                                                                                                                                              
Session Status                online                                                                                                                          
Account                       1amkaiz3n (Plan: Free)                                                                                                          
Version                       3.10.0                                                                                                                          
Region                        Asia Pacific (ap)                                                                                                               
Latency                       309ms                                                                                                                           
Web Interface                 http://127.0.0.1:4040                                                                                                           
Forwarding                    https://b6b7-114-122-84-182.ngrok-free.app -> http://localhost:3000                                                             
                                                                                                                                                              
Connections                   ttl     opn     rt1     rt5     p50     p90                                                                                     
                              0       0       0.00    0.00    0.00    0.00 
```


Setelah menjalankan perintah di atas, ngrok akan memberikan URL yang dapat diakses secara publik, seperti `https://b6b7-114-122-84-182.ngrok-free.app`. Gunakan URL ini untuk mengonfigurasi webhook Anda.


2. **Konfigurasi webhook URL publik** Setelah mendapatkan URL yang dapat diakses secara publik, gunakan untuk mengatur webhook Telegram dan masukkan ke file .env:


	```bash
	TELEGRAM_BOT_TOKEN=<YOUR_TOKEN>
	ADDR=:3000
	WEBHOOK_URL=https://5f9b-114-122-72-105.ngrok-free.app/webhook
	```

3. **Jalankan bot** Setalah konfigurasi webhook selesai,jalan perintah berikut di terminal lain:

	```bash
	cd BookFinderBot-webhook
	go run main.go
	```
Dan akan terlihat seperti ini jika benar melakukan konfigurasi nya:
```bash
INFO[2024-06-06T15:40:19+07:00] Webhook successfully set                     

 ┌───────────────────────────────────────────────────┐ 
 │                   Fiber v2.52.4                   │ 
 │               http://127.0.0.1:3000               │ 
 │       (bound on host 0.0.0.0 and port 3000)       │ 
 │                                                   │ 
 │ Handlers ............. 3  Processes ........... 1 │ 
 │ Prefork ....... Disabled  PID ............. 32151 │ 
 └───────────────────────────────────────────────────┘ 
```


# Cara Deploy BookFinderBot-Webhook di Koyeb

## Pendahuluan
Tutorial ini akan menjelaskan langkah-langkah untuk mendeploy aplikasi bot Telegram menggunakan platform Koyeb. Koyeb adalah platform cloud yang memungkinkan Anda untuk dengan mudah mendeploy dan mengelola aplikasi Anda di infrastruktur cloud. Dengan Koyeb, Anda dapat mengelola aplikasi Anda dengan cepat tanpa perlu menghabiskan banyak waktu untuk konfigurasi infrastruktur.

## Langkah 1: Menyiapkan Repository GitHub
1. Buat repository baru di GitHub untuk proyek Anda.
2. Inisialisasi repository dengan file README.md dan .gitignore yang sesuai dengan kebutuhan proyek Anda.
3. Unggah kode sumber aplikasi bot Telegram Anda ke repository GitHub.

## Langkah 2: Konfigurasi Variabel Lingkungan
1. Buat file `.env` di dalam repository Anda untuk menyimpan variabel lingkungan.
2. Tentukan variabel lingkungan yang diperlukan untuk aplikasi Anda, seperti `TELEGRAM_BOT_TOKEN` dan `TELEGRAM_WEBHOOK_URL`.
3. Isi nilai variabel lingkungan sesuai dengan konfigurasi aplikasi Anda. Misalnya:

```
TELEGRAM_BOT_TOKEN=your_bot_token_here
ADDR=:3000
WEBHOOK_URL=https://your_webhook_url_here
```

## Langkah 3: Konfigurasi Aplikasi
1. Pastikan aplikasi Anda dapat membaca variabel lingkungan dari file `.env` yang telah Anda buat.
2. Gunakan variabel lingkungan yang telah dikonfigurasi dalam kode aplikasi Anda. Misalnya, gunakan `os.Getenv("TELEGRAM_BOT_TOKEN")` untuk mendapatkan token bot Telegram.

## Langkah 4: Menyiapkan Akun Koyeb
1. Buat akun gratis di platform Koyeb (https://koyeb.com).
2. Verifikasi alamat email Anda dan lakukan login ke dashboard Koyeb.

## Langkah 5: Menyiapkan Aplikasi di Koyeb
1. Di dashboard Koyeb, buat aplikasi baru.
2. Beri nama aplikasi Anda dan pilih lingkungan runtime yang sesuai dengan aplikasi Anda.
3. Atur konfigurasi aplikasi seperti CPU, RAM, dan jaringan sesuai dengan kebutuhan Anda.
4. Tambahkan variabel lingkungan yang sama dengan yang telah Anda atur di file `.env`.

## Langkah 6: Deploy Aplikasi ke Koyeb
1. Pada dashboard Koyeb, temukan aplikasi yang telah Anda buat.
2. Gunakan GitOps untuk menyambungkan repository GitHub Anda dengan aplikasi Koyeb Anda.
3. Pilih cabang repository yang akan Anda deploy dan konfirmasikan pengaturan.
4. Koyeb akan mulai mendeploy aplikasi Anda secara otomatis.

## Langkah 7: Memeriksa Status Deploy
1. Pantau status deploy aplikasi Anda di dashboard Koyeb.
2. Pastikan tidak ada kesalahan dalam proses deploy.
3. Setelah deploy berhasil, Anda akan mendapatkan URL endpoint untuk aplikasi Anda.

## Langkah 8: Mengatur Webhook Telegram
1. Gunakan URL endpoint yang diberikan oleh Koyeb sebagai `WEBHOOK_URL` dalam file `.env` Anda.
2. Jalankan aplikasi Anda di Koyeb.
3. Setelah aplikasi berjalan, atur webhook bot Telegram Anda menggunakan URL endpoint tersebut.

## Langkah 9: Uji Aplikasi
1. Uji aplikasi bot Telegram Anda untuk memastikan webhook sudah terhubung dengan benar.
2. Kirim pesan kepada bot Anda untuk memastikan bot merespons dengan baik.

Dengan mengikuti langkah-langkah di atas, Anda akan dapat dengan mudah mendeploy aplikasi bot Telegram Anda menggunakan platform Koyeb. Pastikan untuk memeriksa dokumentasi resmi Koyeb untuk informasi lebih lanjut tentang penggunaan platform.

# Instalasi koyeb CLI

## Unduhan dari GitHub

CLI dapat diinstal dari binary yang telah dikompilasi sebelumnya untuk macOS (darwin), Linux, dan Windows.

### MacOS

```shell
# Dapatkan URL rilis terbaru untuk macOS dari GitHub
LATEST_RELEASE_URL=$(curl -s https://api.github.com/repos/koyeb/koyeb-cli/releases/latest | grep 'http.*koyeb-cli-darwin-x86_64' | awk '{print $2}' | sed 's|[\"\,]*||g')
# Instal versi terbaru sebagai /usr/local/bin/koyeb
curl -sL $LATEST_RELEASE_URL -o /usr/local/bin/koyeb
chmod +x /usr/local/bin/koyeb
```

### Linux

```shell
# Dapatkan URL rilis terbaru untuk Linux dari GitHub
LATEST_RELEASE_URL=$(curl -s https://api.github.com/repos/koyeb/koyeb-cli/releases/latest | grep 'http.*koyeb-cli-linux-x86_64' | awk '{print $2}' | sed 's|[\"\,]*||g')
# Instal versi terbaru sebagai /usr/local/bin/koyeb
curl -sL $LATEST_RELEASE_URL -o /usr/local/bin/koyeb
chmod +x /usr/local/bin/koyeb
```

### Windows

Unduh rilis terbaru: [https://github.com/koyeb/koyeb-cli/releases](https://github.com/koyeb/koyeb-cli/releases).

## Instalasi melalui Go

Untuk menginstal binary `koyeb` terbaru dengan Go, cukup jalankan:

```shell
go get github.com/koyeb/koyeb-cli/cmd/koyeb
```
atau

```shel
go install github.com/koyeb/koyeb-cli/cmd/koyeb
```

atau 

```shell
go install github.com/koyeb/koyeb-cli/cmd/koyeb@latest
```
Jika Anda membutuhkan lingkungan Go, ikuti [dokumentasi instalasi resmi Go](https://golang.org/doc/install).

## Memulai

### Mendapatkan API Token

Untuk menggunakan Koyeb CLI, Anda mungkin memerlukan token API untuk autentikasi. Berikut adalah cara mendapatkannya:

1. **Login ke Dashboard Koyeb:**
   Buka [dashboard Koyeb](https://app.koyeb.com/settings/api).

2. **Navigasi ke API Tokens:**
   Pergi ke `Settings` atau `Account` dan temukan bagian `API Tokens`.

3. **Generate Token:**
   Buat token API baru dengan mengklik tombol `Generate New Token`. Simpan token ini di tempat yang aman.

4. **Konfigurasi Token di Koyeb CLI:**
   Saat Anda menjalankan `koyeb init`, Anda akan diminta memasukkan token API.

```shell
koyeb init
```

Ikuti petunjuk di layar dan masukkan token API Anda saat diminta.


### konfigurasi awal
jalankan `koyeb init` untuk membuat file konfigurasi baru.


```shell
➜ koyeb init
? Do you want to create a new configuration file in(/Users/kbot/.koyeb.yaml)? [y/N]
✗ Enter your api credential: ****************************************************************█
INFO[0004] Creating new configuration in /Users/kbot/.koyeb.yaml
```
### Konfigurasi Aplikasi

Jika Anda belum mengatur aplikasi Anda di Koyeb, Anda bisa membuat aplikasi baru dengan `koyeb create`. Jika aplikasi sudah ada, Anda bisa menggunakan perintah `koyeb update` untuk memperbarui atau melakukan redeploy.

### Penggunaan Umum

```shell
➜ koyeb --help
Koyeb cli

Usage:
  koyeb [command]

Available Commands:
  apps        Apps
  completion  Generate completion script
  help        Help about any command
  login       Login to your Koyeb account
  secrets     Secrets
  services    Services
  version     Get version

Flags:
  -c, --config string   config file (default is $HOME/.koyeb.yaml)
  -d, --debug           debug
  -h, --help            help for koyeb
  -o, --output string   output format (yaml,json,table)
      --token string    API token
      --url string      url of the api (default "https://app.koyeb.com")

Use "koyeb [command] --help" for more information about a command.
```


## Menggunakan koyeb CLI

### Redeploy Aplikasi

Untuk melakukan redeploy aplikasi, Anda bisa menggunakan perintah `koyeb service update`. Pastikan Anda berada di direktori yang berisi file konfigurasi yang diperlukan, seperti `Dockerfile` atau file lainnya yang digunakan untuk mendefinisikan aplikasi Anda.

#### Contoh Penggunaan:

1. **Pilih Service yang Akan Diperbarui:**
   Pertama, Anda perlu mengetahui ID atau nama service yang akan diperbarui. Anda bisa mendapatkan daftar service dengan perintah:

   ```shell
   koyeb service list
   ```

2. **Perbarui atau Redeploy Service:**
   Setelah mengetahui ID atau nama service, gunakan perintah berikut untuk memperbarui atau redeploy service tersebut:

   ```shell
   koyeb service update <service-id> --from <path-to-your-dockerfile-or-other-source>
   ```

   Contoh, jika Anda menggunakan Dockerfile:

   ```shell
   koyeb service update my-service --from .
   ```

3. **Verifikasi Deployment:**
   Anda bisa memeriksa status deployment dengan menggunakan perintah berikut:

   ```shell
   koyeb service status <service-id>
   ```
Dengan mengikuti langkah-langkah ini, Anda dapat dengan mudah melakukan redeploy aplikasi Anda menggunakan Koyeb CLI.