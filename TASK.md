# DevOps Technical Test: Docker & Docker Compose Setup

Dokumen ini berisi instruksi ujian teknis untuk **DevOps Engineer**. Tugas Anda adalah membuat konfigurasi kontainerisasi dari awal (*from scratch*) berupa **`web/Dockerfile`**, **`nginx/Dockerfile`**, dan **`docker-compose.yml`** untuk menjalankan seluruh stack aplikasi **Nginx + Node.js + Redis**.

---

## 1. Arsitektur Aplikasi

Stack aplikasi ini terdiri dari 3 komponen utama yang berjalan dalam 4 kontainer:

```
Architecture:
```
[ Browser / Client ]
│ (Port 80)
▼
[ Nginx ]  ────── (Reverse Proxy / Load Balancer)
┌───┴───┐
▼       ▼
[web1]   [web2]  ─── (Node.js Express App)
└───┬───┘
▼
[ Redis ] ────── (In-Memory Database / Cache)
```

1. **Nginx:** Menerima *traffic* publik di Port 80 dan meneruskan/membagi beban *request* (*load balancing*) ke service `web1` dan `web2`.
2. **Node.js Web App (`web1` & `web2`):** Dua instans aplikasi web Node.js yang memproses *request* dan terhubung ke database Redis.
3. **Redis:** Database *in-memory* backend tempat aplikasi membaca dan menyimpan data.

---

## 2. Tugas

Anda diminta untuk menulis ulang/membuat berkas konfigurasi Docker berikut dari nol:

### 1. `web/Dockerfile`
* Buat file `Dockerfile` di dalam direktori `./web`.
* Gunakan *base image* Node.js Alpine resmi.
* Tentukan *working directory* di dalam kontainer.
* Salin berkas dependensi (`package.json`, `package-lock.json`, `.npmrc`, `.yarnrc.yml`) serta source code (`server.js`).
* Jalankan perintah instalasi dependensi (`npm ci`).
* Tentukan perintah utama untuk menjalankan aplikasi (`npm start`).

### 2. `nginx/Dockerfile`
* Buat file `Dockerfile` di dalam direktori `./nginx`.
* Gunakan *base image* Nginx Alpine resmi.
* Hapus file konfigurasi default Nginx (`/etc/nginx/conf.d/default.conf`).
* Salin berkas `nginx.conf` dari lokal ke direktori konfigurasi Nginx di dalam kontainer (`/etc/nginx/conf.d/default.conf`).

### 3. `docker-compose.yml`
* Buat file `docker-compose.yml` di *root directory* yang mengkoneksikan 4 service berikut:
  * **`redis`**: Menggunakan image `redis:alpine` dan melakukan *port mapping* `6379:6379`.
  * **`web1`**: Di-build dari folder `./web`, memiliki `hostname: web1`, kebijakan restart `on-failure`, dan *port mapping* `81:5000`.
  * **`web2`**: Di-build dari folder `./web`, memiliki `hostname: web2`, kebijakan restart `on-failure`, dan *port mapping* `82:5000`.
  * **`nginx`**: Di-build dari folder `./nginx`, melakukan *port mapping* `80:80`, serta bergantung pada service `web1` dan `web2` (`depends_on`).

---

## 3. Cara Menguji (Verification)

Setelah seluruh berkas selesai dibuat, jalankan stack dengan perintah berikut:

```bash
docker compose up -d --build

Pastikan pengujian berikut berhasil:

Periksa status kontainer dengan docker compose ps. Seluruh service (redis, web1, web2, nginx) harus berstatus Up / Running.

Akses http://localhost:80 melalui browser atau jalankan perintah curl http://localhost:80 beberapa kali. Respon harus menunjukkan rotasi load balancing antara web1 dan web2.
