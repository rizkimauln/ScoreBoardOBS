# Scoreboard OBS Plugin

Scoreboard OBS Plugin adalah web-based overlay sederhana namun terlihat profesional yang dapat digunakan di dalam **OBS Studio** (Open Broadcaster Software) untuk menampilkan timer, nama tim, dan skor pertandingan olahraga secara real-time. 

Plugin ini menggunakan fitur `BroadcastChannel` pada browser modern untuk menghubungkan tampilan control panel (Admin) dengan tampilan scoreboard (Board) secara instan tanpa perlu menjalankan server backend.

## ✨ Fitur Utama

- **Timer Control**: Mulai, Berhenti, Reset timer pertandingan. Terdapat fitur set menit secara custom.
- **Match Status**: Setelan status pertandingan (misal: HALF TIME atau FULL TIME).
- **Extra Time**: Dukungan penambahan waktu (Extra Time) dengan efek animasi geser yang mulus.
- **Team Management**: Mengubah nama tim Home dan Away.
- **Score Management**: Tombol tambah/kurang untuk mengubah skor secara instan.
- **Logo Tim**: Fitur untuk mengunggah dan menampilkan logo masing-masing tim secara langsung.
- **Tampilan Premium**: Menggunakan gaya desain _skew_, efek glassmorphism, dan tipografi modern ala penyiaran olahraga (eSports / Sepakbola).

---

## 🚀 Cara Penggunaan di OBS Studio

### 1. Tambahkan Scoreboard (Tampilan Utama)
1. Buka OBS Studio.
2. Di panel **Sources**, klik tanda **+** dan pilih **Browser**.
3. Beri nama misalnya `"Scoreboard"` atau bebas sesuai keinginan.
4. Centang opsi **Local file**.
5. Klik **Browse** dan pilih file `board.html` yang ada di dalam folder proyek ini.
6. Atur **Width** dan **Height** sesuai kanvas OBS Anda (misalnya Width: `1920`, Height: `1080` atau disesuaikan).
7. Klik **OK**.
8. Tampilan Scoreboard akan muncul di layar (Anda bisa menggeser atau memperbesar ukurannya).

### 2. Buka Control Panel (Admin)
1. Di menu bagian atas OBS, klik **Docks** -> **Custom Browser Docks...**
2. Berikan nama dock (contoh: `"Score Admin"`).
3. Pada kolom **URL**, masukkan _path absolut_ menuju file `admin.html`. 
   - _Contoh format Windows:_ `file:///D:/OBS%20Plugin/Scoreboard/admin.html`
4. Klik **Apply** lalu tutup jendela (Close).
5. Panel Admin akan muncul di layar OBS. Anda bisa meletakkannya (drag and drop) di sisi antarmuka OBS (kiri/kanan/bawah) agar menyatu dengan dock lainnya.

### 3. Cara Mengoperasikan
- Lakukan semua perubahan pada Timer, Skor, Nama Tim, atau upload Logo melalui panel **Score Admin** yang telah Anda siapkan tadi.
- Karena menggunakan API Web, semua perubahan akan langsung (*real-time*) di-render ke layar utama **Scoreboard** tanpa jeda atau proses refresh.

---

## 🛠️ Persyaratan Sistem
- **OBS Studio** versi terbaru.
- Engine browser internal OBS yang mendukung `BroadcastChannel` (secara default sudah didukung pada versi-versi OBS dengan Chromium engine terkini).
- *Catatan:* Karena mengandalkan path lokal `file:///`, pastikan folder proyek tidak dipindah-pindah. Jika folder dipindah, Anda harus memperbarui URL di OBS.

---

## 💡 Kredit
Dibuat oleh **[Rizki Maulana](https://github.com/rizkimauln)**.
