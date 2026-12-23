# Kebijakan Privasi Fasnova

Berlaku mulai 24 Desember 2026

Fasnova dibuat dan dikelola oleh Fathurrizki, Indonesia. Kebijakan ini menjelaskan data apa yang diproses aplikasi Fasnova, ke mana data itu dikirim, dan cara menghapusnya.

## Ringkasan

- Fasnova tidak memiliki server. Pengaturan, data penonton, log, dan backup disimpan di PC Anda, dan pembuat Fasnova tidak dapat melihatnya.
- Fasnova tidak mengirim data penggunaan, tidak menampilkan iklan, dan tidak menjual data.
- Beberapa fitur mengirim data ke layanan lain, seperti TikTok, Euler Stream, Google, dan Microsoft. Daftarnya ada di bawah.
- Pembuat Fasnova hanya menerima data yang Anda kirim sendiri, misalnya saat membeli lisensi atau meminta bantuan.

## Akun Google

Anda perlu masuk dengan akun Google untuk memakai Fasnova.

- **Data yang diminta:** nama, alamat email, foto profil, dan nomor pengenal akun Google. Fasnova tidak meminta akses ke Gmail, Drive, kontak, atau data Google lainnya.
- **Kegunaannya:** menampilkan akun yang sedang dipakai dan memeriksa lisensi yang terikat ke akun itu.
- **Penyimpanan:** di PC Anda dalam bentuk terenkripsi, bersama izin untuk memeriksa ulang akun. Fasnova memeriksanya ke Google setiap kali dibuka dan setiap 3 hari.
- **Pembagian:** data akun Google tidak dikirim ke pembuat Fasnova, kecuali Anda menekan **Chat penjual di WhatsApp**. Tombol itu membuka WhatsApp dengan pesan berisi email dan Kode PC Anda. Penjual baru menerimanya setelah Anda mengirim pesan tersebut.
- **Penghapusan:** buka **Pengaturan → Akun → Keluar**. Data akun dihapus dari PC itu, dan Fasnova meminta Google mencabut izinnya. Anda juga dapat mencabutnya sendiri di [pengaturan akun Google](https://myaccount.google.com/connections).

## Data yang disimpan di PC Anda

Semuanya ada di folder data Fasnova (`%APPDATA%\Fasnova`).

| Data | Isi | Disimpan selama |
|---|---|---|
| Pengaturan dan media | Interaksi, overlay, suara, gambar, dan preset yang Anda buat | Sampai Anda menghapusnya |
| Analitik Live | Ringkasan siaran, serta nama, username, dan jumlah koin, komentar, dan like penonton yang aktif | 30, 60, atau 90 hari sesuai pilihan Anda (bawaan 90) |
| Riwayat gift | Nama, username, dan alamat foto profil pengirim gift, serta jumlah koinnya per hari | 62 hari |
| Papan peringkat dan rekor | Penonton dengan like, koin, atau rekor gift tertinggi | Sampai diganti data siaran berikutnya atau dihapus |
| Backup harian | Salinan pengaturan dan data penonton di atas | 7 salinan terbaru, ditambah 1 salinan per minggu untuk 4 minggu sebelumnya |
| Backup pengaman | Salinan yang sama, dibuat otomatis sebelum Anda memulihkan backup | 10 salinan terbaru |
| Log | Status koneksi, error, dan username TikTok yang dihubungkan. Password, token, dan email disamarkan | Paling banyak 6 file berukuran 2 MB |
| Laporan crash | Isi teknis memori saat Fasnova berhenti mendadak. Tidak dikirim ke mana pun | 10 laporan terbaru |
| Login TikTok (opsional) | Cookie login terenkripsi, serta nama, username, dan ID akun | Sampai Anda keluar dari akun TikTok di Fasnova |
| Password OBS (opsional) | Terenkripsi | Sampai Anda menghapusnya |
| Lisensi | Kunci lisensi, yang memuat nama Anda dan email atau Kode PC | Sampai Anda menghapusnya |

Isi komentar penonton hanya ditampilkan selama Fasnova berjalan dan tidak disimpan ke file. Kode PC dibuat dari pengenal Windows yang sudah diacak, sehingga pengenal aslinya tidak terlihat.

## Data yang dikirim ke layanan lain

Setiap layanan yang dihubungi menerima alamat IP Anda. Server mereka dapat berada di luar Indonesia, dan masing-masing mengikuti kebijakan privasinya sendiri.

### Saat Fasnova dipakai

| Layanan | Data yang dikirim | Kapan |
|---|---|---|
| TikTok | Username siaran yang dihubungkan. Foto penonton dan gambar gift diambil dari TikTok | Saat terhubung, memperbarui gift, dan selama overlay tampil |
| Euler Stream | ID siaran, atau username-nya jika ID tidak tersedia | Saat terhubung, menyambung ulang, dan memperbarui gift |
| Google | Proses masuk dan pemeriksaan ulang akun | Saat masuk, saat dibuka, dan setiap 3 hari |
| GitHub | ID acak pemasangan, untuk memeriksa versi baru dan daftar lisensi yang dicabut | Setelah dibuka, lalu berkala |

### Hanya jika fiturnya dipakai

| Layanan | Data yang dikirim | Fitur |
|---|---|---|
| Google atau Microsoft | Teks yang dibacakan, termasuk komentar dan nama penonton | Baca Komentar dan Bacakan teks (TTS) |
| Google atau Microsoft | Suara mikrofon Anda | Caption Live mode Online |
| TikTok | Login akun TikTok Anda | Sticker Fan Club dan "Hubungkan pakai akun TikTok" |
| Euler Stream | Cookie login TikTok Anda yang diperlukan untuk terhubung | "Hubungkan pakai akun TikTok" (mati secara bawaan, dan meminta persetujuan Anda dahulu) |
| Alamat webhook pilihan Anda | Data kejadian, seperti nama penonton, komentar, atau gift | Interaksi webhook |
| WhatsApp | Email Google dan Kode PC Anda | Tombol **Chat penjual di WhatsApp** |

## Data pembeli lisensi

Saat Anda membeli lisensi, penjual menyimpan nama, email Google atau Kode PC, menu yang dibeli, masa aktif, dan kunci lisensi Anda. Percakapan pembelian juga tersimpan di WhatsApp.

- **Kegunaannya:** membuat kunci, membantu jika ada masalah, memperpanjang lisensi, dan mencabut kunci yang disalahgunakan.
- **Penyimpanan:** di komputer dan backup milik penjual, tidak dibagikan ke pihak lain.
- **Jangka waktu:** selama lisensi aktif dan 1 tahun setelah berakhir.

Daftar kunci yang dicabut diterbitkan di GitHub agar Fasnova dapat memeriksanya. Isinya hanya nomor acak kunci, tanpa nama, email, atau Kode PC.

## Data penonton

Data penonton berasal dari siaran yang Anda hubungkan. Anda yang menentukan apa yang disimpan, berapa lama, dan ke mana data itu dikirim. Jika penonton meminta datanya dihapus, permintaan itu perlu Anda tangani sendiri karena pembuat Fasnova tidak memiliki datanya.

Fasnova belum memiliki tombol untuk menghapus data satu penonton saja. Yang dapat Anda lakukan:

- menghapus catatan satu siaran di **Analitik Live**;
- memilih masa simpan yang lebih pendek di **Analitik Live**;
- menghapus seluruh riwayat gift: tutup Fasnova, lalu hapus `gift-archive.json` dan `gift-archive.json.bak` di folder data.

Salinan di folder backup tetap ada sampai tergantikan, atau sampai Anda menghapusnya lewat **Pengaturan → Buka folder backup**.

## Menghapus semua data

Mencopot Fasnova tidak menghapus datanya, agar pengaturan Anda tetap ada jika Fasnova dipasang lagi. Untuk menghapus semuanya:

1. Di Fasnova, keluar dari akun TikTok (jika pernah masuk), lalu dari akun Google.
2. Tutup dan copot Fasnova.
3. Hapus folder `%APPDATA%\Fasnova`.

## Hak Anda

Anda dapat meminta salinan, perbaikan, atau penghapusan data pembeli yang disimpan penjual melalui kontak di bawah. Permintaan dijawab paling lambat 3 × 24 jam. Jika data lisensi yang masih aktif dihapus, penjual mungkin tidak dapat membantu memulihkan kunci Anda.

## Keamanan

Login Google, login TikTok, dan password OBS dienkripsi untuk akun Windows Anda. Data lain di folder data tidak dienkripsi, jadi orang yang dapat membuka akun Windows Anda juga dapat membacanya. Sebelum menyimpan backup untuk dikirim ke orang lain, matikan **Sertakan data penonton**.

## Anak-anak

Fasnova dibuat untuk streamer yang memenuhi syarat usia siaran TikTok LIVE dan tidak ditujukan untuk anak-anak.

## Perubahan

Jika kebijakan ini berubah, versi barunya diterbitkan di halaman ini beserta tanggal berlakunya.

## Kontak

- Di aplikasi: menu **Hubungi Support**
- TikTok: [@fathurrizkiii](https://www.tiktok.com/@fathurrizkiii)
- Discord: [Fathurrizki](https://discord.com/users/1568381578617299049)
