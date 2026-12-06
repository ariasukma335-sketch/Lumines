# ObrolanKu + Dynamic Island di luar aplikasi (Android)

Cara pakai
1. Buka folder ini di Android Studio (Hedgehog atau lebih baru), tunggu Gradle sync.
2. Run di HP, atau Build > Build APK(s).
3. Buka aplikasi, izinkan "Tampil di atas aplikasi lain" dan notifikasi.
4. Tekan Home. Saat ada pesan/panggilan, pil Dynamic Island muncul di atas aplikasi apa pun.
   Ketuk pil: membuka chat. Geser ke atas: menutup.

Cara kerja
- app/src/main/assets/index.html = ObrolanKu Anda, ditambah 3 perubahan kecil (jembatan window.AndroidIsland).
- Saat ObrolanKu tidak terlihat, pesan dikirim ke pil native lewat AndroidIsland.show().
- IslandService (foreground) berlangganan topik ntfy "obrolanku-KODE" Anda, jadi pil tetap muncul
  walau ObrolanKu ditutup. Tidak perlu memasang aplikasi ntfy lagi.
- Di Android, matikan optimasi baterai untuk ObrolanKu agar service tidak dihentikan sistem.

Tanpa laptop (build di GitHub)
1. Buat repositori GitHub baru, unggah seluruh isi folder ini (termasuk .github/workflows/build.yml).
2. Tab Actions > "Build APK" > Run workflow. Tunggu sekitar 5 menit.
3. Buka hasil run > Artifacts > ObrolanKu-APK, unduh, ekstrak, lalu pasang app-debug.apk di HP.
