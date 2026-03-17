# 🐳 WordPress + MySQL + Redis — Docker Compose Stack

> Tugas Praktikum: Multi-Container Orchestration dengan Docker Compose

---

## 📁 Struktur Project

```
wordpress-docker/
├── docker-compose.yml   # Konfigurasi semua services
└── README.md            # Dokumentasi ini
```

---

## 🚀 Langkah-langkah Menjalankan Stack

### Prasyarat
- Docker Desktop sudah terinstall
- Koneksi internet (untuk pull image pertama kali)

### 1. Buat folder project
```bash
mkdir wordpress-docker
cd wordpress-docker
```

### 2. Pastikan file `docker-compose.yml` sudah ada
Pastikan file `docker-compose.yml` sudah tersedia di dalam folder `wordpress-docker`.
File ini berisi konfigurasi untuk 3 services: **wordpress**, **mysql**, dan **redis**.

### 3. Jalankan semua containers
```bash
docker-compose up -d
```

### 4. Cek status containers
```bash
docker ps
```

### 5. Akses WordPress
Buka browser → `http://localhost:8000`

### 6. Install WordPress
1. Pilih bahasa → klik **Continue**
2. Isi Site Title, Username, Password, dan Email
3. Klik **Install WordPress**
4. Login ke dashboard: `http://localhost:8000/wp-admin`

### 7. Setup Redis Object Cache (Bonus)
1. Login ke dashboard WordPress
2. Pergi ke **Plugins → Add New Plugin**
3. Cari `Redis Object Cache` → **Install Now** → **Activate**
4. Pergi ke **Settings → Redis** → klik **Enable Object Cache**
5. Status akan berubah menjadi **Connected** ✅

### 8. Matikan stack
```bash
docker-compose down
```

---

## 📸 Screenshot

### WordPress Installation Page
> Screenshot halaman instalasi WordPress di http://localhost:8000

![WordPress Installation](screenshots/install_wordpress.png)

---

### WordPress Dashboard
> Screenshot halaman dashboard WordPress setelah login

![WordPress Dashboard](screenshots/wordpress_dashboard.png)

---

### Docker PS — 3 Containers Running
> Screenshot hasil perintah `docker ps` menunjukkan 3 container berjalan

![Docker PS](screenshots/docker_ps.png)

---

### Redis Object Cache — Connected
> Screenshot halaman Settings → Redis menunjukkan status Connected

![Redis Connected](screenshots/redis_connect.png)

---

### Redis CLI Ping Test
> Screenshot hasil perintah `docker exec -it wordpress_redis redis-cli ping`

![Redis Ping](screenshots/redis_ping.png)

---

## ❓ Jawaban Pertanyaan

### 1. Kenapa perlu volume untuk MySQL?

Container Docker bersifat **ephemeral** (sementara), artinya ketika container dihapus atau
di-recreate, semua data di dalamnya akan ikut hilang. Volume berfungsi untuk menyimpan
data MySQL (yang ada di `/var/lib/mysql`) di **host machine** (komputer kita), bukan di
dalam container. Sehingga meskipun container `mysql` di-restart, di-stop, atau bahkan
dihapus sekalipun, seluruh data seperti posts, users, dan settings WordPress tetap
tersimpan dengan aman dan bisa digunakan kembali saat container baru dibuat.

### 2. Apa fungsi `depends_on`?

`depends_on` berfungsi untuk mengatur **urutan startup** antar container di Docker Compose.
Dalam konfigurasi ini, service `wordpress` di-set `depends_on: mysql`, artinya Docker
Compose akan **menunggu MySQL siap terlebih dahulu** sebelum menjalankan container
WordPress. Dengan menggunakan kondisi `service_healthy`, Docker benar-benar menunggu
hingga MySQL merespons dan bukan sekadar container-nya nyala, sehingga mencegah error
"Can't connect to MySQL server" yang terjadi ketika WordPress mencoba konek ke database
yang belum siap.

### 3. Bagaimana cara WordPress container connect ke MySQL?

WordPress terhubung ke MySQL melalui **Docker custom network** bernama `wp_network`.
Ketika semua container berada dalam network yang sama, setiap container dapat saling
berkomunikasi menggunakan **nama service** sebagai hostname (bukan IP address).
Itulah kenapa pada environment variable `WORDPRESS_DB_HOST` diisi dengan `mysql:3306`,
bukan dengan IP address. Docker secara internal meresolve nama `mysql` menjadi IP address
container MySQL secara otomatis melalui mekanisme **DNS resolution internal Docker**.
Inilah salah satu keunggulan Docker networking — kita tidak perlu tahu IP address tiap
container karena cukup pakai nama service-nya.

### 4. Apa keuntungan pakai Redis untuk WordPress?

Redis bertindak sebagai **in-memory object cache** yang menyimpan hasil query database
dan komputasi PHP langsung di RAM. Keuntungannya antara lain:

- **Performa lebih cepat**: Halaman yang sudah pernah dimuat tidak perlu query ulang
  ke MySQL — datanya langsung diambil dari Redis di RAM (microseconds vs milliseconds)
- **Mengurangi beban MySQL**: Query berulang seperti mengambil menu navigasi, widget
  sidebar, atau opsi WordPress hanya dieksekusi sekali ke database, lalu hasilnya
  di-cache di Redis untuk request berikutnya
- **Skalabilitas lebih baik**: Website dapat melayani lebih banyak pengunjung secara
  bersamaan dengan resource server yang sama karena bottleneck di database berkurang
- **Latensi rendah**: Redis menyimpan data di RAM, jauh lebih cepat dibanding
  disk-based database seperti MySQL

---

## 🏗️ Arsitektur Stack

```
Browser
   │
   │ http://localhost:8000
   ▼
┌──────────────────────────────────────────────────┐
│              wp_network (bridge)                 │
│                                                  │
│  ┌───────────────┐       ┌───────────────────┐  │
│  │ wordpress_app │──────▶│  wordpress_db     │  │
│  │ Port 8000:80  │       │  MySQL 5.7        │  │
│  │               │       │  Port 3306        │  │
│  │               │──────▶├───────────────────┤  │
│  │               │       │  wordpress_redis  │  │
│  └───────────────┘       │  Redis alpine     │  │
│          │               │  Port 6379        │  │
└──────────┼───────────────┴───────────────────┘
           │                        │
      ┌────▼─────┐           ┌──────▼──────┐
      │wordpress │           │ mysql_data  │
      │  _data   │           │ redis_data  │
      │ (volume) │           │ (volumes)   │
      └──────────┘           └─────────────┘
```

---

## 🛠️ Troubleshooting

| Masalah | Solusi |
|---------|--------|
| Port 8000 sudah dipakai | Ubah `"8000:80"` menjadi `"8080:80"` di docker-compose.yml |
| MySQL gagal start | Jalankan `docker-compose down -v` lalu `docker-compose up -d` lagi |
| WordPress tidak bisa konek DB | Tunggu 30 detik, MySQL butuh waktu untuk siap |
| Redis tidak terdeteksi | Pastikan plugin Redis Object Cache sudah di-Enable |
