# Cara menjalankan Bot di lokal dengan ngrok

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

