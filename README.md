# DeBritto CBT • Sistem Ujian Matematika Real-Time

**DeBritto CBT** adalah aplikasi *Computer-Based Test* (CBT) berbasis web yang ringan, responsif (*multi-device*), dan berjalan secara *real-time* menggunakan **Firebase Firestore** dan **GitHub Pages**. Dirancang khusus untuk kebutuhan evaluasi Matematika (mendukung rendering persamaan **LaTeX / MathJax**) serta dilengkapi sistem pengawasan anti-kecurangan otomatis.

---

## Fitur Utama

### 1. Portal Peserta Ujian (Siswa)
- **Identitas Terstandar**: Input Nama Lengkap, pilihan dropdown Nomor Presensi (`01`–`36`), pilihan dropdown Kelas (`X 1`–`XII 9`), serta Kode Ujian.
- **Tata Tertib & Mode Layar Penuh (*Fullscreen*)**: Dialog peringatan tata tertib sebelum memulai ujian dan aktivasi layar penuh otomatis di perangkat komputer, laptop, tablet, maupun smartphone.
- **Rendering Matematika LaTeX & Gambar Soal**: Mendukung penulisan rumus matematika inline (`$...$`) dan display (`$$...$$`) dengan skala pecahan/integral yang proporsional, serta tampilan gambar pendukung soal (`JPG`, `JPEG`, `PNG`).
- **Pencatatan Waktu per Nomor Soal**: Merekam durasi waktu (detik) yang dihabiskan siswa pada setiap nomor soal secara otomatis.
- **Pengingat Sisa Waktu 10 Menit**: Dialog notifikasi otomatis muncul ketika sisa waktu pengerjaan mencapai 10 menit terakhir.
- **Anti-Layar Mati (*Screen Wake Lock API*)**: Menjaga layar gawai siswa tetap menyala selama ujian berlangsung.

### 2. Sistem Keamanan & Anti-Kecurangan
- **Deteksi Perpindahan Layar & Fokus**: Mendeteksi perubahan tab browser, perpindahan aplikasi, penarikan status bar/notifikasi, keluar dari mode *fullscreen*, serta pembagian layar (*split-screen / floating window*).
- **Alarm Sirine Peringatan**: Membunyikan sirine alarm berulang disertai getaran perangkat saat terdeteksi pelanggaran.
- **Batas Maksimal 2x Peringatan**: Siswa diberikan maksimal **2x peringatan**; jika melanggar setelah batas tersebut, jawaban yang sudah dipilih akan **otomatis dikunci dan dikirimkan ke guru**.
- **Proteksi Konten**: *Watermark* dinamis identitas siswa pada layar soal, pemblokiran klik kanan, *copy-paste*, dan pintasan keyboard (*PrintScreen*, *Ctrl+C*, *F12*, dll.).

### 3. Portal Administratif Guru
- **Live Monitoring Real-Time**: Memantau daftar peserta aktif, paket soal yang diterima, progres pengerjaan, jumlah pelanggaran, aktivitas terakhir, dan perolehan nilai secara langsung.
- **Manajemen Bank Soal Multi-Paket (Aiken + LaTeX)**:
  - Mendukung unggah file `.txt` atau ketik langsung menggunakan format standar **Aiken**.
  - Kebebasan penamaan paket soal per mapel/tingkatan kelas menggunakan pemisah `=== NAMA PAKET ===`.
  - Penautan manual paket soal mana saja yang digunakan pada suatu **Kode Ujian**.
  - Unggah gambar pendukung (`JPG`, `JPEG`, `PNG`) langsung pada pratinjau masing-masing nomor soal.
  - Pengacakan urutan soal dan pilihan jawaban (*Fisher-Yates Shuffle*) serta distribusi paket otomatis berdasarkan nomor presensi.
- **Ekspor Hasil ke CSV**: Mengunduh rekap nilai lengkap beserta riwayat pelanggaran, total durasi, dan rincian **waktu pengerjaan per nomor soal (dalam detik)**.

---

## Format Penulisan Soal (Aiken + LaTeX)

Gunakan pemisah `=== NAMA PAKET ===` untuk membedakan paket soal sesuai mata pelajaran dan tingkatan kelas:

```text
=== MTK XII - PAKET A ===
Tentukan nilai dari $\lim_{x \to 2} \frac{x^2 - 4}{x - 2}$ adalah ...
A. $0$
B. $2$
C. $4$
D. $8$
E. $\infty$
ANSWER: C

Turunan pertama dari fungsi $f(x) = 3x^4 - 2x^3 + 5x - 7$ adalah $f'(x) = \dots$
A. $12x^3 - 6x^2 + 5$
B. $12x^4 - 6x^3 + 5$
C. $7x^3 - 5x^2 + 5$
D. $12x^3 - 6x^2 - 2$
E. $3x^3 - 2x^2 + 5$
ANSWER: A

=== MTK XII - PAKET B ===
Tentukan nilai dari $\lim_{x \to 3} \frac{x^2 - 9}{x - 3}$ adalah ...
A. $3$
B. $6$
C. $9$
D. $12$
E. $\infty$
ANSWER: B
```

---

## Struktur Repositori & Deployment (GitHub Pages + Firebase)

```text
├── index.html                      # Aplikasi utama DeBritto CBT (HTML, Tailwind CSS, JS, MathJax, Firebase)
├── README.md                       # Dokumentasi repositori
└── .github/
    └── workflows/
        └── deploy.yml              # GitHub Actions untuk injeksi Firebase Secrets & deploy otomatis
```

### Langkah Singkat Menjalankan di GitHub Pages
1. **Siapkan Proyek Firebase**:
   - Aktifkan **Authentication** $\rightarrow$ **Anonymous**.
   - Aktifkan **Firestore Database** beserta *Security Rules*.
2. **Atur GitHub Secrets** (*Settings $\rightarrow$ Secrets and variables $\rightarrow$ Actions*):
   - Tambahkan 6 secret: `FB_API_KEY`, `FB_AUTH_DOMAIN`, `FB_PROJECT_ID`, `FB_STORAGE_BUCKET`, `FB_MESSAGING_SENDER_ID`, dan `FB_APP_ID`.
3. **Aktifkan GitHub Pages** (*Settings $\rightarrow$ Pages*):
   - Pilih **Source**: `GitHub Actions`.
4. **PIN Default Portal Guru**: `1234` *(dapat diubah melalui tab **Pengaturan** di dalam Portal Guru).*

---

## Rekomendasi Pelaksanaan Ujian di Perangkat Siswa
Untuk memaksimalkan penguncian layar pada perangkat mobile (*smartphone*/tablet) selama ujian berlangsung:
- **Android**: Aktifkan mode **Jangan Ganggu (*Do Not Disturb*)** dan fitur bawaan **Sematkan Layar (*App Pinning / Screen Pinning*)** pada browser Chrome.
- **iOS / iPadOS**: Aktifkan **Akses Terpandu (*Guided Access*)** pada browser Safari sebelum menekan tombol **Mulai Ujian**.