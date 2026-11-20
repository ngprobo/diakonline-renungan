# editing.md — Panduan Menulis untuk Suara (TTS)
DiakonLine Renungan · v1 · 21 Nov 2026

Dokumen ini punya dua pembaca:
1. **Penulis** (tim gembala & kontributor): cara menulis supaya hasil suara terdengar wajar.
2. **Developer / Kiro**: aturan yang wajib diterapkan oleh `normalizeBiblicalText()` dan adapter TTS. Bagian bertanda **[ATURAN]** adalah kontrak kode; setiap baris tabelnya harus menjadi unit test.

---

## 0. Prinsip
- **Tulis untuk telinga, bukan untuk mata.** Mesin membaca persis apa yang tertulis.
- Satu gagasan per paragraf. Kalimat idealnya **≤ 20 kata**.
- Baris kosong = pergantian paragraf = jeda sedang + segmen karaoke baru.
- Penulis boleh menulis singkatan biasa (`Mzm. 23:1-3`); normalizer yang mengubahnya. Yang tidak bisa ditebak mesin (pelafalan nama, emosi) ditulis penulis lewat kamus dan tag ekspresi.

---

## 1. Struktur naskah suara [ATURAN]
Naskah dirakit dari field form, berurutan:

```
Renungan harian, {hari}, {tanggal tayang}. [jeda]
{judul}. [jeda panjang]
Bacaan Alkitab diambil dari {referensi dinormalisasi}. [jeda]
{isi ayat}. [jeda panjang]
{isi renungan, per paragraf, dipisah [jeda]}
[jeda panjang] [pelan] Mari kita berdoa. [jeda]
{doa penutup} Amin.
```

- Pembuka per kategori:
  | Kategori | Kalimat pembuka |
  |---|---|
  | Renungan Harian | "Renungan harian, {hari}, {tanggal}." |
  | For Parents | "Panduan For Parents untuk anak usia {kelompok usia}." |
  | Bezaleel | "Renungan Bezaleel, {hari}, {tanggal}." |
  | Khotbah Minggu | "Ringkasan khotbah ibadah Minggu, {tanggal}." |
  | Kesaksian / Sharing | "Kesaksian dari {nama penulis}." / "Sharing dari {nama penulis}." |
  | Audio Khotbah | tidak dirender (file MP3 asli dipakai apa adanya) |
- Jika "Doa penutup" sudah diakhiri "Amin", jangan tambahkan "Amin" kedua.
- Setiap bagian (judul, ayat, tiap paragraf, doa) menjadi satu **segmen** dengan `startTime`/`endTime` untuk karaoke.

---

## 2. Referensi ayat [ATURAN]

### 2.1 Pola
| Tulisan | Dibacakan |
|---|---|
| `Mzm. 23:1-3` | Mazmur pasal dua puluh tiga ayat satu sampai tiga |
| `Yoh. 3:16` | Yohanes pasal tiga ayat enam belas |
| `Yoh 3:16` (tanpa titik) | Yohanes pasal tiga ayat enam belas |
| `1 Kor. 13:4-7` | Satu Korintus pasal tiga belas ayat empat sampai tujuh |
| `1Kor 13:4` (tanpa spasi) | Satu Korintus pasal tiga belas ayat empat |
| `Rm. 8:28, 31` | Roma pasal delapan ayat dua puluh delapan dan tiga puluh satu |
| `Mat. 5:3-12; 6:9` | Matius pasal lima ayat tiga sampai dua belas, dan pasal enam ayat sembilan |
| `Mzm. 23` | Mazmur pasal dua puluh tiga |
| `Mzm. 119:105` | Mazmur pasal seratus sembilan belas ayat seratus lima |
| `Yud. 1:24` / `Yud. 24` | Yudas ayat dua puluh empat (kitab satu pasal: "pasal satu" boleh dihilangkan) |
| `Kej. 1:1–3` (en dash) | Kejadian pasal satu ayat satu sampai tiga |

- Tanda pemisah rentang: `-`, `–`, `—` semuanya = "sampai".
- Angka di depan kitab: 1 = Satu, 2 = Dua, 3 = Tiga (bukan "Pertama").
- Referensi bisa muncul di field ayat **dan** di tengah isi renungan; keduanya dinormalisasi.

### 2.2 Tabel kitab (LAI TB) [ATURAN]
Terima singkatan dengan/tanpa titik, huruf besar/kecil bebas.

**Perjanjian Lama:** Kej Kejadian · Kel Keluaran · Im Imamat · Bil Bilangan · Ul Ulangan · Yos Yosua · Hak Hakim-hakim · Rut Rut · 1 Sam / 2 Sam Satu/Dua Samuel · 1 Raj / 2 Raj Satu/Dua Raja-raja · 1 Taw / 2 Taw Satu/Dua Tawarikh · Ezr Ezra · Neh Nehemia · Est Ester · Ayb Ayub · Mzm Mazmur · Ams Amsal · Pkh Pengkhotbah · Kid Kidung Agung · Yes Yesaya · Yer Yeremia · Rat Ratapan · Yeh Yehezkiel · Dan Daniel · Hos Hosea · Yl Yoel · Am Amos · Ob Obaja · Yun Yunus · Mi Mikha · Nah Nahum · Hab Habakuk · Zef Zefanya · Hag Hagai · Za Zakharia · Mal Maleakhi

**Perjanjian Baru:** Mat Matius · Mrk Markus · Luk Lukas · Yoh Yohanes · Kis Kisah Para Rasul · Rm Roma · 1 Kor / 2 Kor Satu/Dua Korintus · Gal Galatia · Ef Efesus · Flp Filipi · Kol Kolose · 1 Tes / 2 Tes Satu/Dua Tesalonika · 1 Tim / 2 Tim Satu/Dua Timotius · Tit Titus · Flm Filemon · Ibr Ibrani · Yak Yakobus · 1 Ptr / 2 Ptr Satu/Dua Petrus · 1 Yoh / 2 Yoh / 3 Yoh Satu/Dua/Tiga Yohanes · Yud Yudas · Why Wahyu

Alias yang juga diterima: `Mazm`, `Mz`, `Mat`, `Mt`, `Mark`, `Mr`, `Lk`, `Jn`, `Rom`, `Kor`, `Ibrani`, nama kitab lengkap.

> **Hati-hati ambiguitas:** `Am` (Amos) dan `Mi` (Mikha) hanya dianggap kitab bila **langsung diikuti angka pasal** (`Am 5:24`). "am" di tengah kalimat tidak diubah.

---

## 3. Angka, tanggal, waktu, uang [ATURAN]
| Tulisan | Dibacakan |
|---|---|
| `3` | tiga |
| `12` | dua belas |
| `21` | dua puluh satu |
| `100` / `1.000` / `1.250` | seratus / seribu / seribu dua ratus lima puluh |
| `2026` (tahun) | dua ribu dua puluh enam |
| `25/12` atau `25-12` | dua puluh lima Desember |
| `21 Nov 2026` | dua puluh satu November dua ribu dua puluh enam |
| `Rp50.000` / `Rp 50 ribu` | lima puluh ribu rupiah |
| `pk. 07.00` / `07:00 WIB` | pukul tujuh pagi / pukul tujuh pagi Waktu Indonesia Barat |
| `pk. 18.30` | pukul enam tiga puluh sore |
| `50%` | lima puluh persen |
| `ke-3` | ketiga |
| `1)` `2)` di awal baris | pertama, kedua |
| `40 hari` | empat puluh hari |

- Titik ribuan Indonesia (`1.000`) ≠ desimal. Koma = desimal (`2,5` → dua koma lima).
- Bagian hari jam: 04.00–10.59 pagi · 11.00–14.59 siang · 15.00–17.59 sore · 18.00–03.59 malam.

---

## 4. Singkatan gerejawi & umum [ATURAN]
| Tulisan | Dibacakan |
|---|---|
| Pdt. | Pendeta |
| Pnt. | Penatua |
| GI / Ev. | Guru Injil / Evangelis |
| Sdr. / Sdri. | Saudara / Saudari |
| Bpk. / Ibu | Bapak / Ibu |
| SM | Sekolah Minggu |
| PA | Pemahaman Alkitab |
| KKR | Kebaktian Kebangunan Rohani |
| PD | Persekutuan Doa |
| PI | Pekabaran Injil |
| KJ / NKB / PKJ | Kidung Jemaat / Nyanyikanlah Kidung Baru / Pelengkap Kidung Jemaat |
| `KJ 1` | Kidung Jemaat nomor satu |
| dll. / dsb. / yg / dgn / utk | dan lain-lain / dan sebagainya / yang / dengan / untuk |
| TUHAN / ALLAH (kapital LAI) | Tuhan / Allah (dibaca biasa, **tidak dieja**) |
| ay. / ps. | ayat / pasal |

Kata yang ditulis **SEMUA KAPITAL** lainnya (≥ 2 huruf, bukan singkatan terdaftar) dikonversi ke huruf kecil supaya tidak dieja.

---

## 5. Kamus pelafalan [ATURAN + diisi tim]
Disimpan sebagai tabel `pronunciations` (kata → cara baca, opsional fonem IPA untuk mesin yang mendukung SSML `<phoneme>`).

| Kata | Cara baca | Catatan |
|---|---|---|
| Getsemani | Get-se-ma-ni | |
| Bezaleel | Be-za-le-el | nama komunitas — 4 suku kata |
| Yerusalem | Ye-ru-sa-lem | |
| Elohim | E-lo-him | |
| Haleluya | Ha-le-lu-ya | |
| Maranatha | Ma-ra-na-ta | "th" dibaca t |
| Kristus | Kris-tus | |
| Yahweh | Yah-weh | gunakan hanya bila memang dikutip |
| Advent | Ad-vent | |
| Pentakosta | Pen-ta-kos-ta | |
| Mazmur | Maz-mur | |
| _(nama pendeta & gereja lokal)_ | _(diisi tim)_ | wajib diisi sebelum dipakai di suara AI |

Aturan: pencocokan kata utuh, tidak peka huruf besar/kecil. Bila mesin tidak mendukung fonem, ganti kata dengan ejaan bantu (mis. `Maranata`).

---

## 6. Tag ekspresi suara [ATURAN]
Penulis menyisipkan tag di dalam teks (tombol C37 di editor). Tag **tidak pernah dibacakan**.

| Tag | Arti | SSML (Polly/Google/Azure) | ElevenLabs / model ekspresif |
|---|---|---|---|
| `[jeda]` | jeda ±0,6 dtk | `<break time="600ms"/>` | `...` atau `<break time="0.6s"/>` |
| `[jeda panjang]` | jeda ±1,5 dtk | `<break time="1500ms"/>` | `<break time="1.5s"/>` |
| `[pelan]` | kalimat berikut lebih lambat | `<prosody rate="85%">…</prosody>` | sisipkan pada kalimat; atau turunkan speed segmen |
| `[lembut]` | volume & nada lebih rendah | `<prosody volume="soft" pitch="-2st">` | voice setting stability ↑ |
| `[hangat]` | nada hangat, sedikit lambat | `<prosody rate="92%" pitch="-1st">` | tag gaya bila didukung, jika tidak → abaikan |
| `[tegas]` | lebih jelas, tidak tergesa | `<prosody rate="95%" volume="loud">` | sama |
| `[penuh harap]` | nada naik ringan | `<prosody pitch="+1st">` | sama |
| `[penekanan] kata` | tekan 1 kata berikut | `<emphasis level="moderate">kata</emphasis>` | huruf kapital awal / jeda kecil sebelum kata |

Aturan:
- Tag berlaku **sampai akhir kalimat** (tanda `.` `!` `?`), kecuali `[jeda]`/`[jeda panjang]` (titik) dan `[penekanan]` (1 kata).
- Tag tak dikenal → dihapus diam-diam + peringatan di panel naskah.
- Maksimal **1 tag gaya per kalimat**. Lebih dari itu → peringatan "terlalu banyak tag".
- Mesin tanpa dukungan tag → semua tag gaya dihapus, tag jeda diganti `...`.

Contoh:
| Tulisan penulis | Yang dikirim ke mesin (SSML) |
|---|---|
| `[hangat] Tuhan adalah gembalaku. [jeda]` | `<prosody rate="92%" pitch="-1st">Tuhan adalah gembalaku.</prosody><break time="600ms"/>` |
| `[tegas] Jangan takut.` | `<prosody rate="95%" volume="loud">Jangan takut.</prosody>` |
| `Ia [penekanan] tidak pernah meninggalkanmu.` | `Ia <emphasis level="moderate">tidak</emphasis> pernah meninggalkanmu.` |

---

## 7. Yang dibuang atau diganti [ATURAN]
| Masukan | Perlakuan |
|---|---|
| Markdown `**`, `*`, `_`, `#`, `>` , `` ` `` | dihapus, teks tetap |
| URL / email | dihapus (tidak dibacakan) |
| Emoji | dihapus |
| `(…)` pendek ≤ 6 kata | dibaca dengan jeda kecil sebelum/sesudah |
| `(…)` panjang > 6 kata | peringatan ke penulis: "pindahkan ke kalimat sendiri" |
| `[…]` yang bukan tag ekspresi | dihapus + peringatan |
| `&` | dan |
| `/` di antara kata (`dan/atau`) | atau |
| `...` / `…` | jeda kecil |
| Baris kosong ganda | satu batas paragraf |
| Tabel / daftar berpoin | peringatan: ubah ke kalimat |
| Spasi ganda, tab | dirapikan |

---

## 8. Contoh sebelum → sesudah
**A. Renungan harian**
> Tulisan: `Baca **Mzm. 23:1-3**. TUHAN adalah gembalaku 🙏 (lih. juga Yoh 10:11). Ibadah pk. 07.00 WIB.`
> Dibacakan: "Baca Mazmur pasal dua puluh tiga ayat satu sampai tiga. Tuhan adalah gembalaku. lihat juga Yohanes pasal sepuluh ayat sebelas. Ibadah pukul tujuh pagi Waktu Indonesia Barat."

**B. For Parents**
> Tulisan: `Pertanyaan utk anak (4-6 thn): Siapa yg kamu doakan?`
> Dibacakan: "Pertanyaan untuk anak, empat sampai enam tahun. Siapa yang kamu doakan?"

**C. Bezaleel**
> Tulisan: `Target Q4 naik 15%... tapi Ams. 11:3 mengingatkan kita.`
> Dibacakan: "Target kuartal empat naik lima belas persen. [jeda kecil] tapi Amsal pasal sebelas ayat tiga mengingatkan kita."
> _(tambahkan `Q4 → kuartal empat` ke kamus singkatan umum)_

**D. Pengumuman**
> Tulisan: `Persembahan KKR Rp2.500.000 — terima kasih!`
> Dibacakan: "Persembahan Kebaktian Kebangunan Rohani dua juta lima ratus ribu rupiah. terima kasih!"

**E. Tag ekspresi**
> Tulisan: `[pelan] Mari kita berdoa. [jeda panjang] Tuhan Yesus, ...`

---

## 9. Checklist sebelum terbit (penulis)
- [ ] Sudah buka **Lihat naskah suara** dan tidak ada bagian merah/peringatan.
- [ ] Sudah dengarkan **pratinjau** sampai selesai (minimal 1 kalimat untuk suara AI pendeta).
- [ ] Referensi ayat dicek dengan Alkitab LAI TB.
- [ ] Nama orang/tempat baru sudah masuk kamus pelafalan.
- [ ] Untuk Audio Khotbah: ringkasan (bila ada) sudah diperiksa manusia, bukan hanya AI.
- [ ] Kategori, seri, dan tanggal tayang benar; nama penulis tampil benar.

---

## 10. Catatan untuk developer
- Normalizer = **fungsi murni** `(post, options) → { script, ssml, segments[], warnings[] }`. Tidak memanggil jaringan.
- `segments[]` berisi `{ id, kind: 'title'|'verse'|'paragraph'|'prayer'|'intro', text, charStart, charEnd }` untuk karaoke; waktu diisi dari penanda waktu mesin TTS bila ada, kalau tidak dari proporsi jumlah karakter.
- Tabel kitab, singkatan, dan kamus pelafalan disimpan sebagai **data** (JSON / tabel DB), bukan di-hardcode di logika, supaya tim bisa menambah tanpa deploy.
- Setiap baris tabel di §2–§7 menjadi satu kasus uji.
