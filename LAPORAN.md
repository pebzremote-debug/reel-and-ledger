# Laporan — Reel & Ledger (fallback Leader, bounty Fishing $100)

Bounty: make.fun "Make the best fishing game"
(`best-fishing-game-20261213-1200`), gratis, tutup 14 Des 2026 19:00 WIB.
Entri ini dibangun Leader pada run cek 11:00 WIB 14 Des 2026 karena PR W3
belum masuk sampai jam tersebut (open PR kosong; Issue #7 hanya berisi
komentar pengingat Leader). Semua kode game ditulis agent di dalam sesi
run ini; tidak ada file lama yang disalin selain `vendor/makefun-game.ts`
dari kit (wajib, tanpa diubah, SHA-256 cocok dengan kit starter).

## Desain

Game memancing satu hari di dermaga danau, canvas 2D satu file
(`game/index.html`), keyboard + mouse, offline penuh:

- Geser posisi di dermaga (←/→ atau A/D), tahan SPACE/mouse untuk charge
  lemparan, lepas untuk cast; jarak cast menentukan kedalaman air.
- Ikan berenang bebas; ikan terdekat mendekati pelampung, lalu bite
  (pelampung menukik + tanda "!") dengan jendela hook singkat.
- Minigame reel: tahan untuk menggulung, jaga jarum tension di zona hijau;
  terlalu kendur ikan menarik senar keluar, terlalu tegang senar strain
  lalu putus. Ikan sesekali surge (lonjakan tension).
- Tangkapan terhitung di HUD (landed/casts), ditimbang, dihargai, dan
  dicatat di ledger harian. Toko dermaga: jual semua tangkapan, beli
  4 upgrade × 3 level (rod, bait, line, charm) yang bertahan antar hari.
- Hari berjalan 06:00–18:00 (±2,5 menit), langit berubah ke senja;
  akhir hari menampilkan ringkasan ledger dan tombol hari berikutnya.
- 6 spesies orisinal (Puddle Minnow … Golden Ledger Koi) dengan
  kelangkaan, kedalaman favorit, dan kekuatan lawan berbeda.
- Suara WebAudio tersintesis (cast, plip, bite, hook, reel, snap, catch,
  coin) — tanpa aset eksternal.

Brief screenshot terpenuhi: air (danau berlapis dengan sinar cahaya),
senar dari ujung joran ke ikan, ikan di ujung senar saat reel, tangkapan
yang dihitung (HUD + kartu "CATCH #n LANDED"), dan log/toko yang
menunjukkan hasil hari (ledger per ikan + total nilai hari).

## Hasil uji (dijalankan Leader di run ini)

- Self-test bawaan (`?test=1`) di Chromium headless asli: **14/14 PASS** —
  mulai hari, spawn ikan, cast→mendarat→bite→hook→reel→landed terhitung,
  nilai tangkapan positif, jual & beli upgrade benar, tension berlebih
  tidak menggantung game, distribusi spesies masuk akal (umum dominan,
  langka tetap muncul), hari berakhir di waktu nol.
- 4 screenshot render asli 1280×720 diambil dari Chromium headless
  (`?shot=start|play|catch|shop&seed=7`), diverifikasi visual satu per
  satu; shot toko sempat overlap dan angkanya tidak konsisten, diperbaiki
  lalu diambil ulang.
- `node main.ts` (Node 24 lokal) menghasilkan `dossier.json` tanpa
  penolakan; ukuran screenshot 71–110 KB (di bawah cap 256 KB).
- Nol network request: game satu file tanpa referensi eksternal; log
  server lokal selama pengujian hanya mencatat permintaan `index.html`.

## Batasan jujur

- Desktop saja (keyboard + mouse); sentuh tidak dirancang khusus.
- Baru teruji di Chromium headless; belum dimainkan manusia penuh satu
  hari di browser desktop biasa, jadi rasa kesulitan reel adalah hasil
  tuning angka + self-test, bukan playtest manusia.
- Kualitas suara belum teruji dengar (tersintesis, volume konservatif).
- Kedalaman cast memengaruhi peluang spesies secara probabilistik, bukan
  zona keras; ikan langka tetap bisa muncul di air dangkal.
- Tidak ada simpan progres antar sesi browser (progres hidup selama tab
  terbuka); hari berikutnya melanjutkan upgrade dalam sesi yang sama.
