# CAD to PDF

Aplikasi Windows gratis untuk mengubah gambar **DXF/DWG** jadi **PDF vektor**. Tiap kop gambar jadi satu halaman, dan Daftar Isinya dibuat otomatis.

**[Unduh CAD_to_PDF_1.3.1.zip](https://github.com/norrick-bit/CAD-to-PDF/releases)**

> **Jangan unduh dari tempat lain.** Alamat resminya hanya `https://github.com/norrick-bit/CAD-to-PDF/releases`. File bernama sama dari situs lain, atau kiriman lewat chat, bisa saja sudah diubah orang. Cocokkan kode SHA-256-nya sebelum dibuka.

## Fungsinya

- Menemukan semua kop di sebuah gambar, lalu menjadikan tiap kop satu halaman PDF. Bawaannya A3 mendatar.
- Bisa satu file, banyak file, atau satu folder sekaligus. Cukup diseret ke jendelanya.
- Membuat lembar Daftar Isi dari nomor dan judul yang tertulis di kop.
- Tiga mode warna: berwarna, hitam-putih, dan abu-abu.
- Kalau ada AutoCAD versi penuh di komputer Anda, halamannya dicetak lewat AutoCAD. Kalau tidak ada, dipakai mesin bawaan.
- Bekerja tanpa internet, dan tidak pernah mengubah gambar aslinya.

## Syarat

- Windows 11, atau Windows 10 versi 1809 ke atas, yang 64-bit.
- File DXF bisa langsung dibuka, tanpa memasang program lain.
- File DWG perlu AutoCAD versi penuh atau [ODA File Converter](https://www.opendesign.com/guestfiles/oda_file_converter). Tanpa keduanya, simpan dulu gambarnya jadi DXF.

## Cara pakai

1. Unduh `CAD_to_PDF_1.3.1.zip`, lalu cocokkan kode SHA-256-nya.
2. Klik kanan file itu, lalu pilih "Extract All...". Jangan membuka aplikasinya dari dalam ZIP.
3. Buka folder `CAD_to_PDF`, lalu klik dua kali `CAD_to_PDF.exe`. Jangan memindahkan .exe-nya sendirian: ia perlu folder `_internal` di sebelahnya.
4. Seret file DXF atau DWG ke jendelanya, lalu klik **Ekspor PDF**.

Panduan lengkapnya ada di `PANDUAN.pdf` di folder yang sama, atau lewat tombol **Panduan** di aplikasi.

Windows bisa menampilkan "Windows protected your PC", karena aplikasi ini belum bertanda tangan digital. Kalau kode SHA-256-nya cocok, klik "More info", lalu "Run anyway".

## Memastikan file-nya asli

| File | SHA-256 | Hasil scan |
|---|---|---|
| `CAD_to_PDF_1.3.1.zip` | `cfddf3d7369183392a5d16f9a0f147b455716b94005331c0abcf4b203b74aae2` | [VirusTotal](https://www.virustotal.com/gui/file/cfddf3d7369183392a5d16f9a0f147b455716b94005331c0abcf4b203b74aae2) |

Untuk melihat kode file yang Anda unduh, buka PowerShell di folder tempat file itu disimpan, lalu jalankan:

```powershell
Get-FileHash CAD_to_PDF_1.3.1.zip
```

Kode di kolom Hash harus sama dengan yang di tabel; huruf besar atau kecil tidak masalah. Kalau berbeda, hapus file-nya dan jangan dibuka.

## Lisensi

Aplikasi ini gratis, kode sumbernya tertutup, dan disediakan apa adanya, tanpa garansi. Library pihak ketiga di dalamnya tetap memakai lisensinya masing-masing. Daftarnya ada di `LISENSI_PIHAK_KETIGA.md` di dalam ZIP, dan teks lengkapnya di aplikasi: **Tentang**, lalu **Daftar Lisensi**.

CAD to PDF tidak berafiliasi dengan Autodesk, dan tidak dibuat atau disetujui olehnya. AutoCAD dan DWG adalah merek dagang Autodesk, Inc.
