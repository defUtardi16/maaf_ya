# sebuah surat 🤍

Website permintaan maaf: amplop yang bisa dibuka, coretan tangan, foto polaroid, kartu alasan, daftar janji, surat, dan pertanyaan "kamu mau maafin aku?".

## Isi folder

```
index.html                         ← halaman utama (tidak perlu diedit)
assets/js/config.js                ← ✏️ SEMUA TEKS & PENGATURAN DI SINI
assets/js/main.js                  ← animasi & fitur
assets/css/style.css               ← tampilan
assets/foto/                       ← foto-foto (foto-1.jpg … foto-4.jpg)
assets/musik/lagu.mp3              ← taruh lagumu di sini (belum ada)
jawaban/                           ← jawaban dia otomatis tersimpan di sini
.github/workflows/simpan-jawaban.yml  ← robot yang menyimpan jawaban
.nojekyll                          ← biar GitHub Pages tidak memproses ulang file
```

## Cara pakai

1. **Edit `assets/js/config.js`**: nama dia, nama kamu, tanggal kenal, teks-teksnya, dan caption foto.
2. **Lagu**: upload file lagu ke `assets/musik/` dengan nama `lagu.mp3`, lalu isi `judul` dan `penyanyi` di config.
3. **Foto**: ganti atau tambah file di `assets/foto/`, lalu daftarkan di bagian `foto:` di config. Tiga foto pertama tampil di halaman depan.
4. **Upload ke GitHub**: buat repo baru (Public), lalu upload **semua isi folder ini**, termasuk folder `.github`.
5. **Nyalakan GitHub Pages**: buka Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save.
6. Isi `github: { user: "usernamekamu", repo: "namarepo" }` di config supaya tombol "simpan jawaban" muncul.

Website-nya akan ada di `https://usernamekamu.github.io/namarepo/`.

## Tanda coretan di teks

Di dalam teks config, kamu bisa pakai:

| tulis | hasilnya |
|---|---|
| `==kata==` | distabilo kuning |
| `++kata++` | distabilo pink |
| `((kata))` | dilingkari spidol |
| `__kata__` | digaris bawahi |
| `~~kata~~` | dicoret |

## Cara jawaban tersimpan

Kalau dia klik **iya, aku maafin** lalu **simpan jawaban**, GitHub membuka halaman *New issue* yang sudah terisi. Begitu dia klik *Create*, robot di `.github/workflows/simpan-jawaban.yml` menyimpan jawabannya sebagai file baru di folder `jawaban/`, lalu menutup issue-nya.

- Dia perlu punya akun GitHub untuk ini.
- Repo publik bisa dilihat siapa saja, termasuk isi folder `jawaban/`.
- Alternatif tanpa akun: isi `whatsapp: "62xxxxxxxxxx"` di config, nanti muncul tombol **balas lewat WhatsApp**.

## Coba di komputer sendiri

Buka terminal di folder ini lalu jalankan `python -m http.server`, kemudian buka `http://localhost:8000`.
