# Panduan akhir AnesthHub

Isi zip dibagi dua folder:

| Folder | Ke mana | Isi |
| --- | --- | --- |
| `untuk-github` | Repositori GitHub (`penata.id`) | `index.html`, folder `css`, folder `js`, dan `PANDUAN.md` |
| `untuk-supabase` | Supabase → SQL Editor | `supabase-setup.sql` |

## A. GitHub (situs)

1. Buka repositori `penata.id`, lalu pilih **Add file → Upload files**.
2. Buka folder `untuk-github` di komputer, pilih **semua isinya** (`index.html`, `css`, `js`, `PANDUAN.md`), lalu seret ke halaman unggah. Berkas lama akan tertimpa.
3. Tekan **Commit changes**. Tunggu 1–2 menit, lalu buka situs dengan **Ctrl + Shift + R**.

**Penting:** `js/config.js` (alamat dan kunci Supabase) **sengaja tidak disertakan** agar `config.js` di GitHub yang sudah berisi kunci Anda tidak tertimpa. Bila memasang di repositori baru, buat `js/config.js` dengan isi:
```js
window.AH_CONFIG={url:'https://ID-PROYEK.supabase.co',key:'KUNCI-ANON-ATAU-PUBLISHABLE'};
```

Daftar berkas situs:
- `index.html`
- `css/app.css`
- `js/`:
  - `config.js` (sudah ada di GitHub Anda), `db.js`, `boot.js`, `app.js`, `ui.js`, `dash.js`
  - `sumber.js`, `materi.js`, `latihan.js`, `materi2.js`, `materi-kuliah.js`
  - `alat3d.js`, `misi.js`, `konten2.js`, `konten.js`
  - `pribadi.js`, `sim.js`, `online.js`, `admin.js`, `gamemhs.js`, `sosial.js`

## B. Supabase (database)

1. Buka **SQL Editor → New query**, tempel **seluruh** isi `supabase-setup.sql`, lalu tekan **Run**.
   - Matikan terjemahan otomatis browser (Google Translate) sebelum menempel, supaya kodenya tidak berubah.
   - Skrip aman dijalankan ulang. Data yang sudah ada tidak terhapus.
   - Skrip ini membuat atau memperbarui:
     - semua tabel dan aturan keamanan;
     - admin otomatis untuk **muhammadrafiramadhani10@gmail.com** dan **rafipro488@gmail.com**;
     - akun langsung aktif tanpa cek email;
     - **ID 6 digit** untuk setiap pengguna;
     - tabel **teman** dan **pesan**;
     - notifikasi langsung (Realtime).
   - Di bagian bawah hasil, muncul daftar email, peran, dan ID 6 digit setiap pengguna.
2. Pengaturan sekali saja di dasbor:
   - **Otentikasi → Masuk / Penyedia → Email**: matikan **Confirm email**.
   - **Otentikasi → Konfigurasi URL**: isi Site URL dan Redirect URLs dengan `https://golearninghub.github.io/penata.id/`.
   - **Pengaturan Proyek → Kunci API**: salin Project URL dan kunci anon/publishable ke `js/config.js` di GitHub.

## Fitur baru

- **Teman & chat** (sidebar, grup *Saya*):
  1. Setiap pengguna punya ID 6 digit. ID terlihat di halaman Teman & chat dan Profil.
  2. Masukkan ID teman untuk mengirim permintaan, lalu teman menerimanya.
  3. Setelah berteman, Anda bisa saling chat.
  4. Pesan baru muncul sebagai notifikasi bergaya clay disertai bunyi, angka merah di sidebar, dan notifikasi browser bila diaktifkan.
- **Game** dibagi dua:
  - **Game umum**: game lama.
  - **Game mahasiswa**: Kuis kuliah, Hitung cepat (rate syringe pump, tetesan, volume obat, ETT), dan Cocokkan istilah. Semuanya memakai Materi mahasiswa, dan skornya masuk ke Peringkat.
- Tampilan lebih mengilap, disertai efek muncul dan bilah progres saat berpindah halaman.
