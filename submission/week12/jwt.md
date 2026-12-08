# Tugas Week 12 — JWT Login & Proteksi API

**Nama:** Rakha Fernandes
**NIM:** 2411501113
**Mata Kuliah:** Pemrograman Java Web dan Enterprise (PG191)
**Repository:** spring-catalog-api

## Bukti Praktik

| No | Bukti | File |
|----|-------|------|
| 1 | Postman `GET /api/products` tanpa token → `401 Unauthorized` | `1-postman-get-products-tanpa-token-401.png` |
| 2 | Postman login berhasil → `200 OK` | `2-postman-login-berhasil-200.png` |
| 3 | Postman `GET /api/products` dengan Bearer token → `200 OK` | `3-postman-get-products-bearer-200.png` |
| 4 | Browser setelah login berhasil, halaman katalog tampil | `4-browser-katalog-setelah-login.png` |

---

## Question 1: Mengapa JWT lebih baik daripada session-based authentication?

**Jawaban:**

**Stateless.** Server tidak menyimpan sesi di memori. Pada session-based, setiap user yang login menempati slot sesi di server (biasanya di memori atau tabel database). Semakin banyak user, semakin besar beban dan semakin sulit aplikasi dijalankan di banyak server sekaligus — karena server A tidak tahu isi sesi server B, sehingga butuh penyimpanan sesi terpusat.

Dengan JWT, semua informasi yang dibutuhkan sudah ada di dalam token yang dibawa client. Server cukup memverifikasi tanda tangan (signature) dan masa berlaku. Tidak perlu query database untuk tahu "siapa user ini".

**Mudah diskalakan.** Tambah instance backend baru tanpa harus berbagi sesi. Selama semua instance memakai `JWT_SECRET` yang sama, token yang diterbitkan satu instance sah di instance lain. Di kode ini terlihat dari `SessionCreationPolicy.STATELESS` pada `SecurityConfig`:

```java
.sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
```

**Cocok untuk API.** Client bisa berupa browser, aplikasi mobile, atau layanan lain. Session berbasis cookie terikat pada browser dan domain; JWT lewat header `Authorization` bekerja di mana saja.

**Mengurangi beban database.** Session-based menulis ke storage sesi setiap kali login/logout. JWT tidak menyentuh database saat verifikasi — cukup hitung ulang HMAC dari token dan key.

**Jujur soal keterbatasan:** JWT bukan selalu lebih baik. Session lebih mudah dicabut (logout langsung membunuh sesi), sedangkan JWT yang sudah terbit tetap sah sampai kedaluwarsa — pertanyaan 5 membahas ini. Untuk aplikasi monolit kecil dengan satu server, session lebih sederhana dan aman. JWT unggul saat aplikasi perlu diskalakan horizontal atau melayani banyak jenis client.

---

## Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

**Jawaban:**

**`application.properties` ikut masuk Git.** File itu ada di `src/main/resources/`, sehingga setiap `git commit` dan `git push` membawanya. Siapa pun yang punya akses ke repository dapat membaca isinya — termasuk dosen, teman satu kelompok, atau siapa pun jika repo publik. Environment variable tidak pernah masuk repository.

**Secret adalah satu-satunya penjaga JWT.** Siapa yang tahu secret bisa membuat token sendiri yang lolos verifikasi server. Artinya: bisa login sebagai `admin` tanpa tahu password, dan bisa mengakses seluruh `/api/products/**`. Ini setara membocorkan password semua orang sekaligus.

Contoh serangan jika secret bocor:

```java
// Penyerang membuat token sendiri dengan secret yang dia tahu
String palsu = Jwts.builder()
        .subject("admin")
        .expiration(new Date(System.currentTimeMillis() + 86400000))
        .signWith(secretKey, Jwts.SIG.HS256)
        .compact();
// Token ini akan diterima server seolah terbitan resmi
```

**Base64 bukan enkripsi.** Materi lab menegaskan hal ini. Menulis secret dalam bentuk Base64 di `application.properties` tidak mengamankannya — siapa pun bisa melakukan `base64 -d` dan mendapat nilai aslinya.

**Environment variable memisahkan konfigurasi dari kode.** Kode yang sama bisa dijalankan di laptop, server staging, dan produksi dengan secret berbeda. Rahasia produksi tidak pernah menyentuh kode yang di-commit.

Implementasi di proyek ini:

```properties
# src/main/resources/application.properties
app.jwt.secret=${JWT_SECRET}
```

`${JWT_SECRET}` hanya **nama** konfigurasi. Nilainya diambil saat runtime dari environment. Tanpa variabel itu, aplikasi gagal start — memang disengaja, sebagai pengaman.

Pembuatan secret di Windows (sesuai `LAB_GUIDE_WEEK12.md`):

```powershell
$secretBytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($secretBytes)
[Environment]::SetEnvironmentVariable("JWT_SECRET", [Convert]::ToBase64String($secretBytes), "User")
$rng.Dispose()
```

Catatan tambahan: momentum versi sebelumnya sempat menaruh nilai fallback secret langsung di `application.properties`. Itu pelanggaran yang sama dan sudah dihapus. File `.env` untuk keperluan lokal juga sudah masuk `.gitignore`.

---

## Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

**Jawaban:**

**Karena `UsernamePasswordAuthenticationFilter` tidak bisa memproses token Bearer.** Filter bawaan Spring itu hanya membaca `username` dan `password` dari body form login (`application/x-www-form-urlencoded`) lalu memanggil `AuthenticationManager`. Request API kita berbentuk JSON dengan header `Authorization: Bearer ...` — filter itu tidak mengerti bentuk tersebut, sehingga tidak akan pernah mengisi `SecurityContext`.

**Konfigurasi kita mematikan form login** (`formLogin(form -> form.disable())`). Yang tersisa hanya filter buatan sendiri. Filter itu harus mengisi `SecurityContext` **sebelum** otorisasi berjalan.

**Urutan rantai filter menentukan hasil otorisasi.** `AuthorizationFilter` memeriksa isi `SecurityContext` di akhir rantai. Jika JWT filter berjalan setelah otorisasi dievaluasi, konteks masih kosong pada saat pemeriksaan, dan request valid akan ditolak `401` meskipun token benar.

Kode yang menentukan urutan ini:

```java
// SecurityConfig.java
.addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
```

`addFilterBefore` menyisipkan filter kita di posisi `UsernamePasswordAuthenticationFilter`. Posisi itu sudah berada jauh sebelum `AuthorizationFilter`, sehingga `SecurityContext` terisi tepat waktu.

Bagian yang mengisi konteks:

```java
// JwtAuthenticationFilter.java
if (jwtUtils.isTokenValid(token)) {
    String username = jwtUtils.extractUsername(token);
    UsernamePasswordAuthenticationToken authentication =
            new UsernamePasswordAuthenticationToken(username, null, List.of());
    authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
    SecurityContextHolder.getContext().setAuthentication(authentication);
}
```

**Alasan desain Spring Security.** Filter autentikasi memang dirancang berjalan lebih awal di rantai; filter otorisasi sengaja diletakkan paling akhir. Menempatkan filter JWT sebelum `UsernamePasswordAuthenticationFilter` mengikuti pola resmi itu dan menjaga kompatibilitas jika suatu saat form login diaktifkan kembali.

---

## Question 4: Mengapa endpoint `/api/auth/**` harus public, sedangkan `/api/products/**` harus authenticated?

**Jawaban:**

**Paradoks login.** Login adalah pintu masuk untuk mendapat token. Jika `/api/auth/login` juga butuh token, user tidak akan pernah bisa login — untuk mendapat token dia harus punya token dulu. Ini lingkaran yang tidak bisa diputus, sehingga endpoint penerbit token wajib terbuka.

**`/api/auth/**` hanya berisi operasi yang memang untuk pengunjung:** memeriksa kredensial dan menerbitkan token. Endpoint ini tidak membuka data apa pun. Karena itu yang dijaga bukan endpointnya, melainkan **isinya** — yaitu verifikasi username dan password.

```java
// SecurityConfig.java
.requestMatchers("/api/auth/**").permitAll()
.requestMatchers("/api/products/**").authenticated()
```

**`/api/products/**` berisi data bisnis.** `GET` menampilkan daftar produk, `POST`/`PUT` mengubah data, `DELETE` menghapus data. Ini adalah data milik toko. Tanpa proteksi, siapa pun yang tahu URL bisa menghapus seluruh katalog. Karena itu semua method — `GET`, `POST`, `PUT`, `DELETE` — wajib membawa identitas yang sah.

Pembuktian dari pengujian:

| Request | Tanpa token | Dengan Bearer |
|---|---|---|
| `POST /api/auth/login` | `200` (memang harus terbuka) | `200` |
| `GET /api/products` | `401` | `200` |
| `DELETE /api/products/{id}` | `401` | `204` |

**Prinsip hak istimewa minimum (least privilege).** Buka sesedikit mungkin. Hanya jalur yang benar-benar harus terbuka yang dibuka. Semua sisanya ditutup kecuali ada alasan kuat untuk membukanya.

Catatan: `OPTIONS /**` juga `permitAll` karena browser mengirim preflight CORS tanpa header `Authorization`. Ini pengecualian teknis protokol, bukan pelonggaran keamanan — preflight tidak membawa data maupun identitas, hanya menanyakan izin.

---

## Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

**Jawaban:**

**Karena logout di frontend hanya menghapus salinan di browser, bukan token di server.** Ini konsekuensi langsung dari sifat stateless JWT: server tidak menyimpan daftar token aktif, sehingga tidak ada yang bisa dihapus di sisi server.

Kode logout kita:

```javascript
// app.js
logoutButton.addEventListener('click', () => {
    localStorage.removeItem('jwtToken');
    window.location.replace('login.html');
});
```

Yang terjadi: `localStorage` dibersihkan, user dialihkan ke halaman login. **Server tidak diberi tahu sama sekali.** Tidak ada request yang dikirim ke backend.

**Mengapa token lama tetap sah jika dipakai lagi?** Validasi JWT hanya memeriksa dua hal:

1. Tanda tangan cocok dengan `JWT_SECRET` → token memang terbitan server
2. `expiration` belum lewat → token belum kedaluwarsa

Tidak ada pemeriksaan ketiga. Server tidak pernah bertanya "apakah token ini sudah di-logout?". Selama tanda tangan sah dan waktu belum habis, token diterima.

**Konsekuensi nyata.** Kalau token itu tersalin sebelumnya — lewat ekstensi browser berbahaya, XSS, riwayat request DevTools, atau akses fisik ke laptop — penyerang bisa memakainya sampai masa berlaku habis. Masa berlaku di proyek ini 24 jam.

**Cara mitigasi, dari yang paling sederhana:**

1. **Perpendek masa berlaku** — dari 24 jam jadi 15–30 menit. Ini mengurangi jendela penyalahgunaan secara langsung.
2. **Token blacklist** — simpan token yang sudah di-logout di Redis dengan TTL sesuai sisa umurnya, lalu tolak token yang ada di daftar. Ini mengorbankan sifat stateless, jadi pakai hanya bila benar-benar perlu.
3. **Refresh token + access token pendek** — access token berumur menit, refresh token disimpan di `httpOnly` cookie dan bisa dicabut di server.
4. **Simpan token di `httpOnly` cookie, bukan `localStorage`** — JavaScript tidak bisa membacanya, sehingga XSS tidak bisa mencurinya. Trade-off: perlu penanganan CSRF.
5. **Ganti secret** — mencabut **semua** token sekaligus. Efektif tapi kasar; semua user terpaksa login ulang.

**Kesimpulan:** perilaku ini bukan bug, melainkan karakteristik JWT stateless. Frontend sudah benar — perannya hanya menjaga agar token tidak lagi ikut terkirim dari browser tersebut. Keamanan token yang sudah beredar diatur oleh **masa berlaku** dan **kebijakan server**, bukan oleh tombol logout.
