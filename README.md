# Model UMEGA Plus

Model adopsi layanan pemerintahan digital di Indonesia. Arsip ini berisi satu diagram asli, satu diagram struktural dalam format Mermaid, serta tujuh tabel agregat dari sembilan berkas sumber.

- `diagram/` memuat [diagram model pengukuran](diagram/OUTER%20MODEL.png) dan [diagram jalur struktural](diagram/model_struktural.md).
- `smartpls/` memuat lima ekstrak laporan SmartPLS. Masing-masing dibuat dari satu ekspor sumber. Nama konstruk, statistik, dan angka berasal dari ekspor tersebut. Skor individu, residual per kasus, matriks indikator per responden, nama berkas sumber data, dan log eksekusi dikeluarkan.
- `data/distribusi_butir_survei_agregat.csv` memuat distribusi skor 1–5 untuk 90 butir dari 492 baris yang mencatat persetujuan berpartisipasi. Berkas sumber memiliki 493 baris tanggapan, termasuk satu baris yang menyatakan tidak bersedia. Baris tersebut dikeluarkan dari distribusi ini.
- `data/ringkasan_wawancara_agregat.csv` memuat frekuensi jawaban 26 informan pada dua pertanyaan tertutup. Jawaban bebas dan identitas informan disimpan bersama data sumber yang dikelola secara terpisah.

Hasil PLS-SEM untuk sembilan hipotesis tersedia sebagai [Excel](smartpls/pls_sem_9_hipotesis_agregat.xlsx) dan [CSV](smartpls/pls_sem_9_hipotesis_agregat.csv). Kedua format memuat koefisien yang sama. Keluaran ini mencatat koefisien *Perceived Risk → Attitude* sebesar **+0,18064**. [Diagram jalur struktural](diagram/model_struktural.md) menampilkan **−0,181** dari keluaran lain. Verifikasi skoring indikator risiko dan versi estimasi sebelum menggunakan koefisien tersebut dalam manuskrip.

Diagram dan keluaran SmartPLS mencerminkan model saat diekspor. Ringkasan survei dihitung secara terpisah dengan menyaring jawaban persetujuan. Cocokkan jumlah kasus dalam ekspor SmartPLS dengan sampel yang memenuhi syarat sebelum menggunakan keduanya sebagai hasil dari sampel yang sama. CSV menggunakan UTF-8.
