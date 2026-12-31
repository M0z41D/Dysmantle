# DYSMANTLE Save Editor

**🌐 Buka Save Editor: https://m0z41d.github.io/Dysmantle/**

Editor save DYSMANTLE berbasis browser. File diproses secara lokal di perangkat; website tidak mengunggah save ke server.

## Cara menggunakan

1. Buka [DYSMANTLE Save Editor](https://m0z41d.github.io/Dysmantle/).
2. Buat cadangan save asli dari game sebelum mengedit. Jangan gunakan satu-satunya salinan save.
3. Tekan **Buka profile.save / profile.xml**, lalu pilih file save dari perangkat.
4. Setelah file berhasil dibaca, pilih bagian XML pada panel **Bagian save**.
5. Gunakan kotak pencarian untuk menemukan node, ID item, atau nilai.
6. Ubah nilai pada kolom **Value**. Perubahan diterapkan ke data yang sedang berada di memori browser.
7. Untuk pengeditan struktur XML yang lebih luas, tekan **Advanced XML**, ubah XML, lalu pilih **Terapkan XML**. Pastikan XML tetap valid.
8. Tekan **Ekspor profile.save** untuk mengunduh hasil sebagai file baru.
9. Simpan file hasil ekspor secara terpisah. Impor ke game menggunakan mekanisme Export/Import Save yang disediakan game, lalu uji terlebih dahulu.

Tombol **Unduh backup asli** mengunduh salinan byte-for-byte dari file yang dibuka. File sumber tidak ditimpa oleh editor.

## Cara kerja Save Editor

Alur pemrosesan untuk format save modern yang didukung:

1. **Membaca file di browser.** File dipilih melalui kontrol file browser dan dibaca menggunakan JavaScript File API. Tidak ada proses upload ke backend.
2. **Memeriksa header.** Editor memeriksa magic header `10tc` dan panjang data yang tercatat pada header.
3. **Dekompresi.** Library [Pako](https://github.com/nodeca/pako) digunakan untuk mendekompresi payload zlib.
4. **Mencari segmen XML.** Editor mencari segmen XML pada container dan mem-parsing dokumennya sebagai XML.
5. **Menampilkan data.** Elemen array dan atribut node ditampilkan agar dapat dicari serta diedit. Advanced XML menyediakan akses langsung ke dokumen XML.
6. **Membangun ulang file.** Saat ekspor, editor menyerialisasi XML yang telah diedit, mengganti payload XML pada data container hasil dekompresi, mempertahankan byte di luar payload XML, lalu mengompres kembali menggunakan zlib.
7. **Mengunduh hasil.** Header ukuran dan payload terkompresi ditulis kembali menjadi file `profile.save`.

Secara ringkas:

`profile.save → periksa header → zlib decompress → container → XML edit → rebuild container → zlib compress → profile.save`

## Apa yang bisa diedit?

Editor saat ini menyediakan dua tingkat pengeditan:

- **Editor bagian XML:** menampilkan array XML yang terdeteksi dan atribut node di dalamnya. Ini merupakan editor atribut generik, bukan katalog item dengan nama ramah pengguna.
- **Advanced XML:** memungkinkan pengguna mengedit dokumen XML secara langsung, termasuk node dan atribut yang belum memiliki menu khusus.

Dengan demikian, data XML yang ditampilkan dapat diedit pada tingkat struktur/atribut. Namun, tidak semua field telah dipetakan maknanya atau diuji pengaruhnya di dalam game. Mengubah nilai yang salah atau flag progres yang saling bergantung dapat membuat save tidak valid atau menghasilkan perilaku game yang tidak diinginkan.

## Batasan penting

- **Belum merupakan editor semantik lengkap.** Katalog semua item, ID internal, resep, quest, equipment, DLC, dan nilai upgrade belum seluruhnya dipetakan ke kontrol khusus.
- **Binary world state tidak diedit secara semantik.** Byte di luar payload XML dipertahankan apa adanya oleh proses ekspor. Editor tidak menguraikan atau mengubah makna data binary tersebut.
- **Format yang didukung terbatas.** Parser saat ini mengharapkan header `10tc`, payload zlib, container dengan segmen XML yang dikenali, dan root XML `root`. File dengan format atau variasi struktur berbeda dapat ditolak.
- **Kompatibilitas game belum dijamin untuk setiap perubahan.** Keberhasilan parsing dan ekspor tidak otomatis membuktikan bahwa game akan menerima atau memuat save hasil edit.
- **Karakter XML:** ekspor mempertahankan pengkodean byte ISO-8859-1 yang digunakan parser; karakter di luar rentang tersebut ditolak agar tidak diam-diam mengubah data.
- **Koneksi internet diperlukan untuk memuat library Pako dari CDN** ketika halaman dibuka, tetapi file save tetap diproses di browser.

## Keamanan dan praktik terbaik

- Selalu simpan file asli dan backup terpisah.
- Lakukan eksperimen pada salinan save, bukan satu-satunya save utama.
- Ubah satu kelompok data pada satu waktu, ekspor, lalu uji hasilnya sebelum melakukan perubahan berikutnya.
- Jangan menganggap nilai numerik atau flag dapat diubah bebas hanya karena terlihat di XML.
- Jika game menolak save, pulihkan backup asli.

## Teknologi

- HTML, CSS, dan JavaScript
- [Pako](https://github.com/nodeca/pako) untuk kompresi/dekompresi zlib
- Browser DOMParser dan XMLSerializer untuk membaca serta menulis XML
- GitHub Pages untuk hosting statis

## Pengembangan

Repository: https://github.com/M0z41D/Dysmantle

Kontribusi berikutnya yang direncanakan meliputi katalog ID item yang tervalidasi, editor khusus karakter/inventory/material/equipment/quest/world progress, dukungan varian format save, dan pengujian round-trip menggunakan save cadangan.

---

**Disclaimer:** DYSMANTLE dan seluruh aset/merek terkait merupakan milik pemegang haknya. Proyek ini merupakan alat komunitas yang tidak berafiliasi dengan atau didukung oleh 10tons Ltd.
