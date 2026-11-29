# Refleksi
Bukti apa yang diperlukan sebelum memperluas distribusi beta?
jawab: bukti test automate CI berhasil, jalanin 'dart format --output=none --set-exit-if-changed .', analize fatal infos lulus, flutter test lulus, AAB, APK release.
Bagaimana Anda memutuskan untuk menahan atau melanjutkan rilis?
jawab: saya liat apakah hasil test nya sudah lulus semua, lalu cek apakah ci juga sudah lulus. Lalu cek apakah aplikasi bisa dijalankan dengan baik di emulator. Jika sudah bagus maka saya lanjutkan.
Data apa yang tidak perlu dikirim ke layanan monitoring?
jawab: Isi catatan, Email atau password, Token atau API key, nama identiitas pengguna, URL kredensial.

# Menyiapkan kandidat rilis
![kandidat](<screenshots/kandidat commit.png>)
![1](screenshots/analyze-fatal-infos_test.png)<br><br>
![2](screenshots/AAB.png)<br><br>
![3](screenshots/apk-release.png)

# Mendistribukasikan
![1](screenshots/upload-apk.png)
![2](<screenshots/nambah tester.png>)
![3](screenshots/nambah-tester.png)
![4](screenshots/notes.png)
![5](screenshots/distribusi.png)

# terhubung ke Crashlytics/Analytics (Tapi aplikasi saya tidak crash jadi belum dapat laporan crash)
![crash](screenshots/crash.png)