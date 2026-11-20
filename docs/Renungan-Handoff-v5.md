# DiakonLine Renungan — Handoff Document v5
## Prototipe Interaktif Renungan Harian (Jemaat + Studio Penulis)
### Updated: 21 November 2026

---

## Ringkasan
Prototipe single-file HTML (`renungan_prototipe_v5.html`, ±70 KB) dalam bingkai ponsel 390×820. Berjalan di browser tanpa backend; data demo disimpan di `localStorage` (kunci `diakon_renungan_v5`). Lanjutan dari DiakonLine (penjadwalan pelayan) dengan pola visual yang sama: avatar inisial berlingkar aksen, tombol Keluar merah muda (#FDECEC / #E8D0CE / #C0392B).

**Model produk (sudah diputuskan):**
- Satu web ala Medium. **Membaca bebas tanpa login**; tombol **Tulis** selalu terlihat dan mengarah ke Masuk/Daftar.
- **Siapa pun yang login boleh menerbitkan** (tanpa tahap approval). Profil penulis selalu tampil.
- Beranda ala Spotify: rak geser per kategori.
- **1 kategori = 1 kanal.** Kanal punya sampul, deskripsi, jadwal (diatur admin).
- **Seri** opsional, lintas kategori, diisi di form.
- **Tag** = tag ekspresi suara di editor (intonasi), **bukan** tag topik.
- Audio bisa digenerate **walau masih draf**.
- **Audio Khotbah** = upload MP3 asli, hanya didengarkan; ringkasan & form opsional.

---

## File
| File | Isi |
|---|---|
| `renungan_prototipe_v5.html` | Prototipe utama (acuan alur & komponen) |
| `preview_kanal_audio_khotbah.html` | Preview awal kanal (sudah digabung ke v5 sebagai P14) |
| `editing.md` | Panduan menulis untuk suara + aturan normalizer (kontrak kode) |
| `KIRO_PROMPT_renungan.md` | Prompt Kiro Track C (normalizer + adapter TTS) & D (Supabase + RLS) |
| `Renungan-Handoff-v5.md` | Dokumen ini |

Lokasi permanen: `agent_files/artifacts/renungan_harian/`.

---

## Design tokens (prototipe)
| Token | Nilai | Pakai |
|---|---|---|
| `--page-bg` | #F6F4EF | latar |
| `--page-card` | #FFFFFF | kartu, panel |
| `--page-ink` / `--page-ink2` / `--page-mute` | #1E2A2B / #5B6667 / #98A1A2 | teks |
| `--page-line` | #E4E0D7 | garis |
| `--page-accent` / `-soft` | #1F6F5C / #E3F0EB | aksi utama, avatar |
| `--page-amber` | #F4E3C1 | sorotan karaoke |
| `--page-dark` | #14201F | hero, pemutar |
| Warna kategori | umum #1F6F5C · parents #C8793A · bez #2F4A6B · khotbah #3A2F2A · kes #7A4E6E · sharing #5E6B3A · audio #5A2A2A | sampul bawaan |
| Font | Manrope (UI) · Lora (judul, ayat) | |

> Catatan: hijau & font ini **tebakan**, karena handoff DiakonLine v45 tidak memuat token warna. Samakan dengan file HTML DiakonLine v45 bila tersedia.

---

## Peta halaman & komponen
Toggle "Tampilkan nama halaman & komponen" di panel kiri menampilkan label ini di layar.

### Sisi Jemaat
| Kode | Nama | Komponen |
|---|---|---|
| **P1** | Beranda | C1 Topbar · C1a Tombol Tulis · C2 Filter Kategori · C3 Kartu Renungan Hari Ini · C4 Jejak Saat Teduh · C5–C9 Rak per kategori (judul rak › membuka kanal) · rak "Baru Terbit untuk Kamu" (muncul setelah ada terbitan baru) |
| **P2** | Pembaca Renungan | C17 Kepala (badge kategori, **badge tanggal**, label Suara AI) · C18 Kartu Penulis + Ikuti · C19 Bilah Aksi (Dengarkan, **Salin tautan**, Unduh MP3, **Simpan ke Pustaka**) · C19a Teks ikut baca (ketuk paragraf = loncat) · C19c Satu hal yang saya bawa (catatan privat) |
| **P3** | Pemutar Penuh | C12 Sampul · C13 Penggeser waktu · C14 −15 · ⏮ · ▶/❚❚ · ⏭ · +15 · C14a Berikutnya · C14b Kecepatan / MP3 / Salin tautan · C15 Teks ikut baca |
| — | Pemutar Mini | C10: tersembunyi sampai ada audio diputar; tetap tampil saat dijeda; tombol ✕; hilang otomatis saat selesai |
| **P4** | Jelajah & Cari | C20 Kolom cari · C21 Hasil |
| **P5** | Pustaka Saya | C22 Filter Semua/Draf/Terbit/Disimpan · C23 **Daftar baris** (titik warna, judul, kategori·status·tanggal, Edit, ⬇ MP3) |
| **P6** | Profil Penulis | C25 Kepala profil · C26 Daftar tulisan |
| **P14** | Halaman Kanal | C50 Sampul · C51 Nama & penulis · C52 Putar terbaru/Jeda · C53 Deskripsi·kategori·jadwal·jumlah episode · C54 Filter seri (otomatis) · C55 Daftar episode (tanggal, badge seri, judul, ringkasan / "Tanpa ringkasan · audio saja", putar di baris, bar progres, sisa waktu / Selesai didengar) |

### Sisi Penulis
| Kode | Nama | Komponen |
|---|---|---|
| **P7** | Masuk / Daftar | Sheet; mode Daftar menambah kolom nama lengkap (tampil sebagai penulis) |
| **P8** | Studio — Dasbor | C30 Pilih cara menulis (Ketik / Upload dokumen / Upload MP3) · C31 Daftar tulisan & status · C41 Pengaturan kanal · C32 Pintasan panduan |
| **P9** | Editor · Ketik Teks | C33 Pilih sumber · C35 Form · C36 Suara & bahasa · C37 Tag ekspresi · C38 Generate & status audio · C38a Simpan draf / Pratinjau / Terbitkan |
| **P10** | Editor · Upload Dokumen | C34a Area unggah .docx/.pdf → isi form |
| **P11** | Editor · Upload MP3 Khotbah | C34b Area unggah; kategori terkunci "Audio Khotbah"; C36–C38 disembunyikan; ringkasan opsional + "Buat ringkasan dengan AI" |
| — | Form (C35) | C35a Kategori & usia (usia muncul untuk For Parents) · C35b Seri · C35c Seri baru (sheet) · Judul · Referensi ayat · Tanggal tayang · Isi ayat · Isi renungan · Doa penutup |
| **P12** | Lembar Terbitkan | Ringkasan kategori·usia·seri·tanggal (read-only) · C39 Kartu penulis · centang "sudah dengar pratinjau & cek ayat" · Terbitkan |
| **P13** | Panduan Menulis untuk Suara | C40 Ringkasan editing.md dengan contoh sebelum → sesudah |
| **P15** | Pengaturan Kanal (admin) | C60 Pilih kanal · C61 Sampul (unggah, crop persegi, peringatan <1400 px, pakai bawaan) · C62 Nama, deskripsi, jadwal, Lihat kanal, Simpan |

---

## Kategori & kanal
| key | Kategori | Kanal | Catatan |
|---|---|---|---|
| umum | Renungan Harian (Jemaat Umum) | Renungan Harian Jemaat | TTS |
| parents | For Parents | For Parents | + kelompok usia: Batita 0–3, Kecil 4–6, Tengah 7–9, Besar 10–12 |
| bez | Renungan Bezaleel | Renungan Bezaleel | profesional |
| khotbah | Khotbah Minggu | Ringkasan Khotbah Minggu | ringkasan teks, TTS |
| audio | Audio Khotbah | Audio Khotbah Ibadah Minggu | MP3 asli, dengar saja |
| kes | Kesaksian | Kesaksian Jemaat | |
| sharing | Sharing | Sharing | |

---

## Alur status
**Tulisan:** `draft` → `published`. Edit tulisan terbit + Simpan draf = **revisi draf**; versi publik tidak berubah sampai Terbitkan lagi.

**Audio (C38), terpisah dari status tulisan:**
1. Naskah dinormalisasi — menyala saat "Lihat naskah suara" atau Generate
2. Audio dibuat
3. Audio siap — draf otomatis tersimpan bersama audio; ⬇ MP3 aktif di editor, Studio, dan Pustaka

Teks diubah setelah audio dibuat → bar kosong + "Generate ulang supaya audio sesuai" (`stale`).

---

## Arsitektur data prototipe
```javascript
POSTS[]   // {t, ref, cat, age?, seri?, a, d:'Sabtu, 21 Nov 2026', dur:'4:10', verse, body[], pray, audioOnly?, sum?, ai?}
MY[]      // tulisan penulis login: {t, ref, date:'YYYY-MM-DD', cat, age, seri, verse, body, pray, k:'draft'|'pub', mode:'ketik'|'dok'|'mp3', audio, mp3ok, postIdx?, rev?, upd}
CATS{}    // key → {n, c(class warna)}
CH{}      // key → {n, d, j, img?}  (kanal)
SERIES[]  // nama seri
S         // state: user, cur, playing, t, dur, rate, saved[], notes{}, prog{postIdx: detik}, newIds[], libF, kCat, kSeri, editIdx, editMode, gen
// persist(): localStorage 'diakon_renungan_v5' setiap 2 dtk + beforeunload
// resetDemo(): hapus kunci + reload
```
Fungsi kunci: `normalize()` / `normRef()` / `terbilang()` (versi mini normalizer), `segTimes()` (waktu karaoke proporsional karakter), `playPost()` (buka pemutar penuh), `playInline()` (putar dari daftar kanal), `saveDraft()`, `doPublish()`, `renderKanal()`, `saveKS()`.

---

## Batasan prototipe
- Suara = Web Speech API browser (`id-ID`); tidak menghasilkan MP3. Waktu pemutar & karaoke memakai timer perkiraan.
- Audio Khotbah tanpa suara (hanya simulasi waktu).
- Unduh MP3, upload dokumen, ringkasan AI, salin tautan (alamat contoh) = simulasi.
- Data hanya di browser yang dipakai; belum sinkron antarperangkat.
- Login = simulasi (satu akun demo "Hana Tanuwijaya", admin).
- **Belum diuji sistematis di browser** — skenario di bawah adalah daftar uji yang perlu dijalankan.

---

## Test Scenarios (v5)
1. **Baca tanpa login** — Beranda → kartu → Pembaca: badge tanggal tampil; Salin tautan → toast; Simpan ke Pustaka → "✓ Di Pustaka".
2. **Dengarkan** — tombol Dengarkan → Pemutar Penuh; ⏮/⏭, ±15, kecepatan; tutup → pemutar mini tetap; ✕ → hilang.
3. **Karaoke** — Pembaca, ketuk paragraf ke-3 → audio loncat, paragraf disorot amber.
4. **Gerbang Tulis** — logout, ketuk Tulis → sheet Masuk; Daftar menampilkan kolom nama.
5. **Draf persisten** — Studio → Ketik → ubah judul → Simpan draf → muat ulang → Pustaka › Draf → Edit → isi kembali.
6. **Generate di draf** — editor → Lihat naskah suara (langkah 1 menyala, ayat & tag diwarnai) → Generate → 3 langkah → ⬇ MP3 di Pustaka. Ubah teks → status stale.
7. **Tag ekspresi** — klik `[pelan]` → tersisip di posisi kursor; Usulkan otomatis → 3 tag.
8. **Seri baru** — Seri › "+ Seri baru…" → buat → terpilih → terbitkan → filter seri muncul di kanal.
9. **Upload MP3** — Studio → Upload MP3 → ketuk area → kategori terkunci Audio Khotbah → Simpan draf → Terbitkan → muncul di "Baru Terbit untuk Kamu" & kanal Audio Khotbah.
10. **Revisi tulisan terbit** — Edit "Gembala yang Tidak Pernah Lelah" → Simpan draf → status "ada revisi draf"; versi publik belum berubah.
11. **Kanal** — Beranda › Audio Khotbah › → filter seri → putar di baris → jeda → sisa waktu; P15 unggah sampul → Simpan → Lihat kanal.
12. **Reset** — panel kiri › Reset data demo → kembali ke data contoh.

---

## Keputusan terbuka
1. Token warna & font final — perlu file HTML DiakonLine v45.
2. Hubungan dengan DiakonLine: modul di dalamnya (login & navigasi sama) atau app terpisah dengan gaya sama.
3. Mesin TTS pertama (prompt Kiro: Amazon Polly) — cek dulu ketersediaan suara Bahasa Indonesia.
4. Nama pendeta & gereja lokal untuk kamus pelafalan (editing.md §5).
5. Moderasi pasca-terbit: siapa boleh menurunkan tulisan yang bermasalah bila semua orang bisa langsung terbit.
6. Kloning suara pendeta: kapan masuk, bentuk dokumen izin.
7. Transkrip otomatis Audio Khotbah: ditunda (saat ini hanya ringkasan opsional).

---

## Version History
| Versi | Perubahan utama |
|---|---|
| v1 | Beranda rak Spotify, Pembaca + karaoke, Pemutar, Studio, 3 cara input, Panduan |
| v2 | Simpan draf → Pustaka, kategori pindah ke form, MP3 → rak Baru Terbit, tanggal di kartu |
| v3 | Kategori Audio Khotbah, Dengarkan → layar penuh (⏮⏭), Salin tautan, Simpan ke Pustaka, tag ekspresi, status audio 3 langkah, ⬇ MP3 |
| v4 | Pustaka jadi daftar baris, persistensi localStorage, preview kanal |
| v5 | 1 kategori = 1 kanal (P14), Pengaturan Kanal (P15), seri di form + Seri baru, filter seri otomatis, pemutar mini ✕, progres dengar |

---

*Handoff prepared by AWS Quick, 21 Nov 2026*
