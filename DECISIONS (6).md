# DECISIONS — ULTIMATE MECHANIC LIFE

- Format: Architecture Decision Record (ADR) ringkas.
- Tanggal dokumen: 2026-12-16 (Fase 1, Draft 0.7 — revisi cross-review #6)
- Dokumen terkait: [ARCHITECTURE.md](ARCHITECTURE.md), [CONTRACTS.md](CONTRACTS.md)
- **Peringatan:** belum ada kode yang dikompilasi/diuji di Unity. Konsekuensi di bawah adalah analisis, bukan hasil pengukuran.

## Status keputusan
Setiap keputusan punya dua dimensi yang dipisahkan:
- **Persetujuan** (oleh pengguna): **Diterima** | **Diusulkan** (menunggu persetujuan eksplisit pengguna) | **Ditunda** | **Digantikan**.
- **Implementasi/verifikasi**: *belum diimplementasikan* | *diimplementasikan, belum diuji* | *teruji* (hanya setelah lulus kompilasi/tes/pengukuran). Saat ini **tidak ada** keputusan yang sudah diimplementasikan atau teruji.

Aturan: status **Diterima** hanya diberikan atas pernyataan eksplisit pengguna. Usulan baru dari AI (Claude/ChatGPT/Copilot) selalu **Diusulkan**. Bila satu keputusan memuat prinsip yang sudah disetujui dan rincian yang baru diusulkan, keduanya ditulis terpisah.

## Cara memakai dokumen ini
- Keputusan baru = entri baru dengan ID berikutnya. Jangan menimpa entri lama; tandai `Digantikan oleh D-xxx`.
- Perubahan yang menyentuh API/format data wajib memperbarui CONTRACTS.md (§9 Riwayat) di PR yang sama.

## Indeks

| ID | Judul | Persetujuan | Implementasi / verifikasi |
|---|---|---|---|
| D-001 | GitHub sebagai single source of truth, docs-first | Diterima | Proses kerja; tanpa kode |
| D-002 | Tiga assembly awal dan aturan dependensi | Diterima | Belum diimplementasikan |
| D-003 | Domain bebas UnityEngine; kode Unity di Assembly-CSharp | **Diusulkan** | Belum diimplementasikan; kelayakan `noEngineReferences` belum diverifikasi |
| D-004 | Pemisahan Definition dan Runtime State | Diterima | Belum diimplementasikan |
| D-005 | Vehicle Component System berbasis slot tree | Konsep: Diterima; aturan rinci: **Diusulkan** | Belum diimplementasikan |
| D-006 | Definisi konten sebagai JSON, bukan ScriptableObject | **Diusulkan** | Belum ada; hanya contoh di CONTRACTS §5 |
| D-007 | Aturan ID: string stabil + GUID string | Prinsip: Diterima; pola regex/format: **Diusulkan** | Belum diimplementasikan |
| D-008 | EventBus instance-based, event struct, target minim GC | Prinsip: Diterima; aturan rinci E-1…E-11 dan `IDeferredQueue`: **Diusulkan** | Belum diimplementasikan; klaim GC belum terbukti |
| D-009 | ServiceRegistry sederhana, hanya di composition root | Diterima | Belum diimplementasikan |
| D-010 | Save JSON, recovery, aturan perlindungan tulis, single-flight, migrasi | **Diusulkan** | Belum diimplementasikan; API berkas Android belum diverifikasi (OQ-7) |
| D-011 | Bootstrap lewat kode, minim scene/prefab manual | **Diusulkan** | Belum diimplementasikan |
| D-012 | Serializer Newtonsoft hanya di Unity layer | **Diusulkan** | Belum diverifikasi (OQ-4, OQ-8; ARCHITECTURE §15) |
| D-013 | Target performa adalah hipotesis | Prinsip: Diterima; metrik H-5…H-10: **Diusulkan** | Belum diukur |
| D-014 | CI ditunda ke Fase 1.5 dengan gerbang bukti | Diterima | Gerbang Fase 1.5 belum dijalankan |
| D-015 | Mulai dari satu garasi dan satu kendaraan contoh | Diterima | Belum diimplementasikan |
| D-016 | Alur kerja multi-AI dan tata cara perubahan kontrak | **Diusulkan** | Berjalan informal; belum disetujui |
| D-017 | Harness `dotnet test` untuk kode domain | **Diusulkan** (hipotesis) | Belum dibuat; diverifikasi di Fase 1.5 |
| D-018 | Kepemilikan part: `IPartCustody`, `PartLedger`, `PartTransferService` | **Diusulkan** | Belum diimplementasikan |
| D-019 | Validasi ketercapaian perakitan: simulasi, pemeriksaan konten, urutan deterministik | **Diusulkan** | Belum diimplementasikan |
| D-020 | `SaveDataValidator` sebagai gerbang validasi global save | **Diusulkan** | Belum diimplementasikan |
| D-021 | Titik commit transaksi dan event pasca-commit (`TransactionalEventBus`) | **Diusulkan** | Belum diimplementasikan |
| D-022 | Logging best-effort (`SafeLog`) pada jalur exception-safety | **Diusulkan** (baru) | Belum diimplementasikan |


---

## D-001 — GitHub sebagai single source of truth, docs-first
- **Persetujuan:** Diterima · **Implementasi:** proses kerja, tanpa kode
- **Konteks:** Tiga AI (Claude, ChatGPT, Copilot) bekerja lewat pengguna sebagai perantara; konteks mudah terpecah dan tidak sinkron.
- **Keputusan:** Repo GitHub adalah satu-satunya sumber kebenaran untuk kode, dokumen, dan konten. `docs/ARCHITECTURE.md`, `docs/CONTRACTS.md`, `docs/DECISIONS.md` ditulis dan disetujui **sebelum** implementasi.
- **Alasan:** Semua AI menerima konteks yang sama (disalin dari repo); keputusan terlacak lewat riwayat Git.
- **Konsekuensi:** (+) Review silang konsisten. (−) Perlu disiplin memperbarui dokumen setiap kontrak berubah; dokumen dapat usang bila diabaikan.

## D-002 — Tiga assembly awal dan aturan dependensi
- **Persetujuan:** Diterima · **Implementasi:** belum diimplementasikan (belum ada asmdef)
- **Konteks:** Rancangan awal terlalu banyak modul (Diagnostics, Inventory, Economy, …) untuk tahap tanpa kode.
- **Keputusan:** Mulai dengan **tiga** asmdef: `UML.Core`, `UML.Data`, `UML.Vehicle`. Arah: `Core ← Data ← Vehicle`; Unity layer di atas semuanya; tidak boleh ada circular dependency; modul baru hanya bila ada kebutuhan nyata dan dicatat di sini (ARCHITECTURE §4.1, §5 DR-1…DR-7).
- **Alasan:** Kompilasi inkremental lebih cepat, dependensi searah, kompleksitas minimum. Asmdef berlebih juga menambah file konfigurasi yang sulit dibuat tanpa Editor.
- **Konsekuensi:** (+) Sederhana, mudah diuji. (−) Modul masa depan dapat memerlukan refactor kecil saat dipisah dari `Data`/`Vehicle`; model data draft (Fault, Inventory) sementara berada di `UML.Data`.

## D-003 — Domain bebas UnityEngine; kode Unity di Assembly-CSharp
- **Persetujuan:** Diusulkan — menunggu persetujuan pengguna · **Implementasi:** belum diimplementasikan; kelayakan `noEngineReferences` belum diverifikasi
- **Konteks:** Tanpa Unity Editor, kompilasi dan pengujian tidak mungkin dilakukan di HP.
- **Keputusan:** `UML.Core`, `UML.Data`, `UML.Vehicle` memakai `noEngineReferences: true` (tanpa `UnityEngine`, `UnityEditor`, `MonoBehaviour`, `ScriptableObject`, `Resources`, `Debug.Log`). Semua kode yang menyentuh Unity berada di **Unity layer** (namespace `UML.Unity.*`) pada `Assembly-CSharp`, tanpa asmdef untuk saat ini.
- **Alasan:** Domain dapat dikompilasi dan diuji sebagai C# murni di luar Unity (lihat D-017). Tanpa asmdef untuk Unity layer, ada lebih sedikit file `.asmdef`/`.meta` yang harus dibuat manual.
- **Konsekuensi:** (+) Logika inti teruji tanpa lisensi/Editor; arsitektur bersih. (−) Perlu adaptor tipis (loader, logger, view); `Debug.Log` diganti `ILog`; Unity layer tetap tidak teruji sampai Fase 3. Unity layer tanpa asmdef berarti kompilasinya ikut `Assembly-CSharp` (lebih lambat bila besar); dapat dipisah belakangan lewat keputusan baru.

## D-004 — Pemisahan Definition dan Runtime State
- **Persetujuan:** Diterima · **Implementasi:** belum diimplementasikan
- **Keputusan:** Definition (statis, read-only, dari file konten) dipisahkan total dari State (dinamis, disimpan). State merujuk definisi hanya lewat ID.
- **Alasan:** Save kecil dan stabil; definisi dapat diperbarui tanpa merusak save; mudah diuji.
- **Konsekuensi:** (+) Save hanya berisi state; konten dapat diperbarui. (−) Perlu lookup lewat `IDefinitionCatalog`; ID yang hilang harus ditangani (CONTRACTS §7.4).

## D-005 — Vehicle Component System berbasis slot tree
- **Persetujuan:** konsep slot tree Diterima; aturan rinci (CONTRACTS §6.2–§6.4, §6.8) Diusulkan · **Implementasi:** belum diimplementasikan
- **Keputusan:** Kendaraan = pohon slot; part dipasang pada slot. Aturan: kategori + fitment cocok, induk harus terpasang, anak dilepas dulu, penghalang akses harus kosong, alat harus tersedia, dan part harus berstatus `InTransit` pada ledger saat dipasang (CONTRACTS §6.2–§6.3, §6.8). Graf prasyarat pelepasan harus acyclic, dan ketercapaian rakit/bongkar-penuh divalidasi lewat pemeriksaan konten dan simulasi (CONTRACTS §6.4, D-019).
- **Alasan:** Model realistis (bongkar bertahap) yang tetap sederhana dan dapat divalidasi secara deterministik; validasi berada di domain, bukan UI.
- **Alternatif ditolak:** (a) daftar part datar tanpa hubungan — tak mendukung urutan bongkar; (b) auto-lepas anak saat induk dilepas — mengurangi realisme dan membuat inventaris/side effect sulit dilacak.
- **Konsekuensi:** (+) Dapat diuji penuh tanpa Unity. (−) Penulis konten harus menjaga graf acyclic (divalidator memberi kesalahan jelas); tidak memodelkan slot berjumlah dinamis atau part majemuk (ditunda).

## D-006 — Definisi konten sebagai JSON, bukan ScriptableObject
- **Persetujuan:** Diusulkan — menunggu persetujuan pengguna (mengubah usulan awal ScriptableObject) · **Implementasi:** belum ada; hanya contoh JSON di CONTRACTS §5
- **Konteks:** ScriptableObject berformat YAML + GUID `.meta`, dibuat dan diwiring lewat Editor — tidak realistis dari HP. JSON dapat diedit di Acode dan di-review sebagai diff teks.
- **Keputusan:** Definisi (`vehicle`, `part`, `tool`, `fault`) berupa file JSON, satu definisi per file, dengan amplop `kind`/`schema` (CONTRACTS §5), dimuat dari `Resources/Definitions/` oleh `ContentLoader`.
- **Alasan:** Dapat dikerjakan dari HP, merge/diff bersih (satu file per definisi mengurangi konflik antar-AI), tidak bergantung GUID, dapat dimuat di luar Unity untuk pengujian.
- **Konsekuensi:** (+) Alur HP-friendly; domain tetap murni. (−) Tidak ada inspector/validasi visual; validasi harus lewat `VehicleDefinitionValidator`; `Resources` kurang ideal untuk skala besar (sementara dapat diterima karena JSON kecil; evaluasi Addressables pada OQ-5); ScriptableObject dapat ditambahkan nanti sebagai pembungkus di Unity layer bila dibutuhkan.

## D-007 — Aturan ID: string stabil + GUID string
- **Persetujuan:** prinsip (string stabil + GUID string) Diterima; pola regex dan format "N" Diusulkan · **Implementasi:** belum diimplementasikan
- **Keputusan:** Definisi memakai ID string stabil (`^[a-z][a-z0-9_]*(\.[a-z0-9_]+)*$`, maks 64, dengan awalan jenis). Instance runtime memakai GUID string format "N" huruf kecil. Slot ID unik per kendaraan. ID definisi tidak boleh diganti tanpa migrasi (CONTRACTS §2).
- **Alasan:** Aman untuk save, mudah dibaca di diff dan log, tidak bergantung urutan atau referensi objek.
- **Konsekuensi:** (+) Stabil dan portabel. (−) Salah ketik ID baru ketahuan saat validasi/runtime (bukan saat kompilasi); mengganti nama konten memerlukan migrasi.

## D-008 — EventBus instance-based, event struct, target minim GC
- **Persetujuan:** prinsip (sederhana, tanpa boxing/alokasi tak perlu, tanpa klaim zero GC) Diterima; aturan rinci E-1…E-11 dan `IDeferredQueue` Diusulkan · **Implementasi:** belum diimplementasikan; klaim GC belum terbukti
- **Konteks:** `struct` saja tidak menjamin tanpa alokasi; boxing dan alokasi delegate tetap dapat menghasilkan garbage.
- **Keputusan:** `EventBus` berbasis instance dengan API generik (`Publish<T>`, `Subscribe<T>`, `where T : struct`), array handler copy-on-write dengan snapshot dispatch, delegate di-cache, tanpa boxing/LINQ/closure di jalur publish, exception handler diisolasi per handler, publish bersarang dibatasi kedalamannya, dan operasi non-re-entrant dijadwalkan lewat `IDeferredQueue` (CONTRACTS §3.2 E-1…E-11). Klaim yang dipakai: **minim alokasi dari EventBus itu sendiri**; tidak ada klaim zero GC.
- **Alasan:** Menghindari sumber garbage yang umum; instance memudahkan pengujian.
- **Konsekuensi:** (+) Dapat diuji; aman terhadap perubahan langganan saat dispatch. (−) Handler yang di-unsubscribe saat dispatch masih bisa terpanggil sekali (handler harus toleran); `Subscribe`/`Unsubscribe` mengalokasi array; disiplin penggunaan diperlukan (simpan delegate); klaim performa baru valid setelah dibuktikan Profiler (H-4, H-10).

## D-009 — ServiceRegistry sederhana, hanya di composition root
- **Persetujuan:** Diterima · **Implementasi:** belum diimplementasikan
- **Keputusan:** `ServiceRegistry` berbasis instance dengan `Register/TryGet/Get`. Dipakai hanya di composition root/Unity layer; kode domain menerima dependensi lewat constructor.
- **Alasan:** Mencegah *service locator* menyebar menjadi dependensi tersembunyi; mudah diuji.
- **Konsekuensi:** (+) Domain tetap murni. (−) Wiring manual di Bootstrap, constructor lebih panjang.

## D-010 — Save JSON, schemaVersion, penulisan atomik, migrasi
- **Persetujuan:** Diusulkan — menunggu persetujuan pengguna · **Implementasi:** belum diimplementasikan; perilaku API berkas di Android belum diverifikasi (OQ-7)
- **Keputusan:** Save berupa JSON dengan `schemaVersion` dan `saveCounter`. Seluruh jalur muat/verifikasi melewati `SaveDataValidator` (D-020). Penulisan berurutan aman: `.tmp` → baca-ulang + validasi → promosi → baca-ulang `.json` → baru hapus `.tmp`. Aturan perlindungan tulis WP-1…WP-8 (CONTRACTS §7.1a): berkas valid tidak pernah ditimpa oleh berkas non-valid, `.bak` hanya diperbarui dari `.json` yang valid (tidak pernah dari berkas rusak), berkas rusak disalin ke karantina sebelum ditimpa, `.tmp`/`.bak` tidak dihapus sebelum hasil promosi terbukti valid. Saat load, `.json`, `.tmp`, `.bak` dievaluasi dan dipilih yang `Valid` dengan `saveCounter` tertinggi (counter berkas rusak diabaikan; matriks R1–R12, CONTRACTS §7.3); bila semuanya gagal, tidak ada yang ditimpa dan berkas disalin ke karantina. Hanya satu operasi save/load per slot (single-flight; permintaan save saat sibuk digabung). Save ditolak bila ada transaksi berjalan, `InTransitCount != 0`, atau `IntegrityFault` (CONTRACTS §6.8, §7.2). Perilaku pause/quit/penghentian paksa mengikuti CONTRACTS §7.2b: save sinkron di dalam `OnApplicationPause(true)` bila state `dirty`, tanpa jalur yang melewati prasyarat; penghentian tanpa callback ditangani recovery saat start. Migrasi berantai; save dari versi lebih baru ditolak; ID tidak dikenal dikarantina, bukan dihapus.
- **Alasan:** Android dapat mematikan proses kapan saja; kerusakan save harus dapat dipulihkan; format teks mudah di-debug.
- **Konsekuensi:** (+) Setiap titik berhenti proses meninggalkan minimal satu berkas valid (secara desain; belum diuji). (−) Ukuran lebih besar daripada biner; lebih banyak kode yang harus diuji (recovery, karantina, migrasi); hanya satu generasi `.bak`; perilaku `File.Replace`/`Flush(true)` di Android belum diverifikasi (OQ-7).

## D-011 — Bootstrap lewat kode, minim scene/prefab manual
- **Persetujuan:** Diusulkan — menunggu persetujuan pengguna · **Implementasi:** belum diimplementasikan
- **Keputusan:** Inisialisasi game memakai `[RuntimeInitializeOnLoadMethod(BeforeSceneLoad)]`; objek runtime dibuat lewat kode; scene/prefab dibuat seminimal mungkin dan hanya di Fase 3 dengan Editor. Konvensi: anak GameObject kendaraan bernama sama dengan `slotId`.
- **Alasan:** Scene/prefab merujuk GUID `.meta` dan berformat YAML yang rawan rusak bila diedit tanpa Editor (R-1, R-2).
- **Konsekuensi:** (+) Mengurangi ketergantungan pada Editor. (−) Wiring via kode lebih verbose dan tidak visual; tetap butuh Editor untuk URP asset, scene, dan prefab.

## D-012 — Serializer Newtonsoft hanya di Unity layer
- **Persetujuan:** Diusulkan — menunggu persetujuan pengguna · **Implementasi:** belum diverifikasi (OQ-4, OQ-8; ARCHITECTURE §15)
- **Keputusan:** JSON diproses dengan Newtonsoft.Json lewat paket `com.unity.nuget.newtonsoft-json`; enum sebagai nama string. Serializer hanya di Unity layer (`ContentLoader`, `SaveService`); domain tidak bergantung pada serializer. `JsonUtility` tidak dipakai (dukungan dictionary/nullable terbatas, enum sebagai angka). Kelayakan diuji dengan rencana ARCHITECTURE §15 (resolusi paket, Mono vs IL2CPP, managed stripping, `link.xml` bila perlu); **semua belum terverifikasi**. Domain engine-free tidak dapat memakai `[Preserve]`, sehingga `link.xml` menjadi mekanisme pelestarian bila dibutuhkan.
- **Alasan:** Kontrol format yang lebih baik; domain tetap murni.
- **Konsekuensi:** (+) Format fleksibel, domain terisolasi. (−) Ketersediaan paket di Unity 6 dan perilaku di build IL2CPP/stripping Android belum diverifikasi (OQ-4, OQ-8). Jika uji gagal dan tidak dapat diperbaiki dengan `link.xml`, diperlukan keputusan pengganti (mis. `JsonUtility` dengan DTO adaptor di Unity layer, atau serializer lain).

## D-013 — Target performa adalah hipotesis
- **Persetujuan:** prinsip (hipotesis, diverifikasi Profiler) Diterima; metrik H-5…H-10 Diusulkan · **Implementasi:** belum diukur
- **Keputusan:** Semua angka performa (H-1…H-10 di ARCHITECTURE §11) berstatus hipotesis dan harus diverifikasi dengan Profiler di perangkat Android nyata. Metrik mencakup CPU, GPU, RAM, memori texture, loading, dan GC; angka awal hanyalah titik awal kalibrasi setelah baseline diukur. Tidak ada klaim performa yang ditulis sebagai fakta sebelum diukur.
- **Konsekuensi:** (+) Menghindari asumsi keliru. (−) Pengukuran baru dapat dilakukan di Fase 3; arsitektur dapat perlu penyesuaian setelahnya.

## D-014 — CI ditunda ke Fase 1.5 dengan gerbang bukti
- **Persetujuan:** Diterima · **Implementasi:** gerbang Fase 1.5 belum dijalankan
- **Konteks:** Build/test Unity di GitHub Actions (mis. GameCI) membutuhkan lisensi Unity yang aktif dan *secrets*; batas menit gratis dan jalur aktivasi dari HP belum terbukti.
- **Keputusan:** **Tidak ada workflow CI di Fase 1.** Fase 1.5 mengikuti gerbang:
  1. Kumpulkan persyaratan resmi Unity Personal dan GitHub Actions/GameCI (termasuk batas penggunaan repo privat vs publik).
  2. Coba aktivasi lisensi manual (jalur dari HP); catat hasil di dokumen ini.
  3. Simpan *secrets* hanya setelah jalur aktivasi terbukti; uji dengan workflow minimal `workflow_dispatch` yang hanya menguji aktivasi.
  4. Baru setelah itu tambahkan compile/test/build.
  Jika langkah 1–3 gagal, CI Unity tidak dibuat dan jalur pengujian beralih ke D-017 + pengujian di PC saat tersedia.
- **Alasan:** Mencegah konfigurasi yang bergantung pada asumsi yang belum teruji.
- **Konsekuensi:** (+) Tidak ada CI yang rusak/menyesatkan. (−) Tidak ada kompilasi otomatis Unity sampai Fase 1.5 selesai.

## D-015 — Mulai dari satu garasi dan satu kendaraan contoh
- **Persetujuan:** Diterima · **Implementasi:** belum diimplementasikan
- **Keputusan:** Cakupan awal: satu garasi, satu kendaraan contoh (`vehicle.sedan_basic`, lima slot, lihat CONTRACTS §5). Open world, FPS/TPS, ekonomi, pelanggan ditunda.
- **Alasan:** Membuktikan siklus pasang/lepas, save, dan performa sebelum memperluas.
- **Konsekuensi:** (+) Risiko kecil, iterasi cepat. (−) Beberapa desain (streaming dunia, jumlah kendaraan banyak) belum teruji.

## D-016 — Alur kerja multi-AI dan tata cara perubahan kontrak
- **Persetujuan:** Diusulkan — menunggu persetujuan pengguna · **Implementasi:** berjalan informal sebagai cara kerja; belum disetujui
- **Keputusan:** Peran: Claude (arsitektur/kode inti), ChatGPT (review silang), Copilot (review PR di repo). Relay memakai format KONTEKS/TUGAS/OUTPUT (ARCHITECTURE §12.2). Perubahan kontrak: PR yang menyentuh CONTRACTS.md (+ DECISIONS.md bila menyangkut keputusan). File C# memakai penanda `// Status: UNCOMPILED` sampai lulus kompilasi.
- **Alasan:** Menjaga konsistensi walau tiga AI tidak berbagi memori; mencegah klaim "sudah diuji" yang keliru.
- **Konsekuensi:** (+) Jejak keputusan jelas. (−) Overhead relay manual oleh pengguna.

## D-017 — Harness `dotnet test` untuk kode domain
- **Persetujuan:** Diusulkan (hipotesis) — menunggu persetujuan pengguna · **Implementasi:** belum dibuat; diverifikasi di Fase 1.5
- **Keputusan:** Bila domain benar-benar bebas Unity (D-003), buat proyek tes .NET (LangVersion 9) yang meng-*compile* file `Core/Data/Vehicle` langsung dari folder Unity dan menjalankan unit test, **tanpa lisensi Unity**. Tidak dibuat di Fase 1.
- **Alasan:** Memberi sinyal kompilasi/tes untuk logika inti walau Editor belum tersedia.
- **Konsekuensi:** (+) Umpan balik dini, gratis. (−) Tidak menjamin kompatibilitas Unity (mis. fitur C# yang berbeda); lulus harness ≠ lulus Unity; perlu menjaga kode domain mematuhi batasan bahasa di ARCHITECTURE §12.4.

---

## D-018 — Kepemilikan part: `PartLedger` + `PartTransferService`
- **Persetujuan:** Diusulkan — menunggu persetujuan pengguna · **Implementasi:** belum diimplementasikan
- **Konteks:** `Install` versi 0.1 hanya mencegah duplikasi di kendaraan yang sama. Satu `partId` bisa berada di kendaraan A dan inventaris sekaligus, atau hilang bila `Remove` berhasil tetapi penempatan ke inventaris gagal.
- **Keputusan:** (1) `PartLedger` mencatat lokasi tiap part (`VehicleSlot`/`Inventory`/`InTransit`), diturunkan dari state saat load, tidak disimpan. (2) `VehicleAssembly` dan `VehicleFactory` hanya bergantung pada antarmuka sempit `IPartCustody` (tanpa pengetahuan tentang inventaris); `Install` mensyaratkan `InTransit` (OWN-1…OWN-5) dan `InvalidPartInstance` menolak ID/nilai tak valid. (3) `VehicleAssembly` atomik dengan urutan tetap validasi → custody → penugasan slot → publish; operasi custody/ledger atomik (LD-8) (V-1). (4) `PartTransferService` (orkestrator; nama alternatif `VehicleInventoryTransaction` bila disetujui) adalah satu-satunya jalur memindahkan part antara inventaris dan kendaraan. (5) Rollback **berbasis observasi** (R1–R4): membalik hanya yang benar-benar terjadi memakai primitif internal `IAssemblyRevert` (`RevertInstall`/`RevertRemove`, tanpa aturan dan tanpa event), lalu memverifikasi himpunan terdampak terhadap snapshot; bila pembalikan atau verifikasi gagal → `IntegrityFault` dan **tidak ada klaim rollback sukses**. Kegagalan `VerifyAgainst` setelah `Install` berhasil selalu menimbulkan `IntegrityFault` (CONTRACTS §6.8.4). (6) Transaksi = satu pemanggilan sinkron dengan titik commit yang didefinisikan; `CommitSerial` adalah sumber kebenaran `dirty` (andal walau pengiriman event gagal); event hanya dikirim setelah commit (D-021); save ditolak bila `InTransitCount != 0`, transaksi aktif, atau `IntegrityFault` (CONTRACTS §6.8.6, §7.2).
- **Alasan:** Menjamin invarian "satu part, satu tempat" dan tanpa kehilangan/duplikasi saat operasi gagal.
- **Alternatif ditolak:** (a) `VehicleAssembly` mengelola inventaris — melanggar pemisahan tanggung jawab dan dependensi; (b) hanya memvalidasi saat save — terdeteksi terlambat; (c) transaksi di Unity layer — tidak teruji tanpa Editor.
- **Konsekuensi:** (+) Dapat diuji penuh di luar Unity dengan injeksi kegagalan per tahap (CONTRACTS §10.9); `VehicleAssembly` tidak bergantung pada inventaris; kegagalan di titik mana pun menghasilkan state identik atau `IntegrityFault`. (−) Kompleksitas baru (`InTransit`, snapshot, R-seq, `IAssemblyRevert`, `IntegrityFault`, seam probe internal); identitas penuh seluruh state hanya dibuktikan di tes, sedangkan di produksi diverifikasi pada himpunan terdampak dengan `VerifyAgainst` sebelum save sebagai jaring kedua; bug pada primitif pembalikan hanya terdeteksi lewat R4 atau tes; `PartLedger` dan `PartTransferService` sementara di `UML.Vehicle` dan mungkin dipindah saat modul Inventory dibuat (keputusan baru); mutator dan seam internal memerlukan `InternalsVisibleTo` untuk tes.

## D-019 — Validasi ketercapaian perakitan: simulasi + pemeriksaan konten
- **Persetujuan:** Diusulkan — menunggu persetujuan pengguna · **Implementasi:** belum diimplementasikan
- **Konteks:** Pemeriksaan siklus graf saja tidak menangkap slot yang tak mungkin diisi (tak ada part kompatibel), alat yang tidak ada di catalog, atau selisih antara aturan validator dan aturan runtime.
- **Keputusan:** `VehicleDefinitionValidator` berjalan tiga tahap: (A) struktur, termasuk deteksi penghalang yang merupakan leluhur dan siklus graf pelepasan; (B) konten terhadap catalog (part kompatibel ada, alat ada); (C) **simulasi** rakit-penuh lalu bongkar-penuh memakai `VehicleAssembly` yang sama dengan runtime (CONTRACTS §6.4, kode `def.sim.*`). **Konvensi graf:** sisi `Y → X` berarti `Y` harus kosong sebelum `X` dapat dilepas; `TryComputeOrder` memakai Kahn standar atas sisi itu (tie-break `slotId` ordinal terkecil) sehingga keluarannya langsung urutan bongkar, dan urutan rakit adalah kebalikannya. `DefinitionCatalogValidator.ValidateAll` memeriksa **seluruh** definisi: kendaraan bermasalah ditolak, lainnya tetap dipakai. Kasus mustahil/valid dan **urutan aktual** (replay serta kontrol negatif arah) ditetapkan sebagai spesifikasi uji di CONTRACTS §10.1–§10.2.
- **Alasan:** Satu mesin aturan untuk validasi dan runtime; kesalahan konten ketahuan saat load, bukan saat pemain terjebak.
- **Konsekuensi:** (+) Kendaraan yang mustahil dirakit/dibongkar ditolak sejak dini. (−) Waktu load bertambah (H-9, perlu diukur); simulasi memakai semua alat sehingga tidak membuktikan ketersediaan alat/part bagi pemain (urusan progres/ekonomi).

---

## D-020 — `SaveDataValidator` sebagai gerbang validasi global save
- **Persetujuan:** Diusulkan (baru) — menunggu persetujuan pengguna · **Implementasi:** belum diimplementasikan
- **Konteks:** `VehicleStateValidator` hanya melihat satu kendaraan terhadap definisinya sehingga tidak dapat menangkap `vehicleId`/`partId` ganda lintas objek. Tanpa gerbang tunggal, jalur load dan verifikasi tulis bisa menerapkan pemeriksaan yang berbeda.
- **Keputusan:** Satu `SaveDataValidator` (hanya-baca) memeriksa struktur, metadata, keunikan `vehicleId` (I-8) dan `partId` (I-4) di seluruh kendaraan dan inventaris, format ID (I-9), lalu mendelegasikan aturan per-kendaraan ke `VehicleStateValidator` dan membangun `PartLedger` (satu-satunya implementasi keunikan `partId`). `SaveDataNormalizer` adalah satu-satunya langkah yang mengubah data (koleksi null → kosong; clamp `condition`/`dirt` dengan Warning) dan selalu melapor. Gerbang ini dipakai pada load dan pada verifikasi `.tmp`/`.json` setelah menulis (CONTRACTS §6.9, SV-1…SV-3). Batas tanggung jawab dengan `VehicleAssembly` ditetapkan di CONTRACTS §6.9.1: validator global menjaga **titik awal** (state saat load), `VehicleAssembly` dan `PartTransferService` menjaga **setiap operasi** runtime.
- **Alasan:** Satu definisi "save valid"; save yang korup tidak masuk ke sistem; tidak ada pemeriksaan ganda antara validator per-kendaraan dan global.
- **Alternatif ditolak:** (a) menambah cek lintas-objek ke `VehicleStateValidator` — tidak punya konteks seluruh save; (b) deteksi duplikasi hanya saat runtime — save korup sudah terlanjur dimuat; (c) validator memperbaiki otomatis — menyembunyikan korupsi dan melanggar WP.
- **Konsekuensi:** (+) Kontrak validasi tunggal dan teruji. (−) Biaya waktu validasi setiap load/verifikasi (masuk H-9, perlu diukur); normalizer mengubah data sebelum validasi sehingga perubahannya harus dilaporkan dengan benar.

---

## D-021 — Titik commit transaksi dan event pasca-commit (`TransactionalEventBus`)
- **Persetujuan:** Diusulkan (baru) — menunggu persetujuan pengguna · **Implementasi:** belum diimplementasikan
- **Konteks:** Pada rev 0.3, event `PartInstalled`/`PartRemoved` terbit saat transaksi masih berjalan. Akibatnya handler dapat melihat part `InTransit`, transaksi yang dibatalkan (kompensasi) meninggalkan jejak event palsu (`PartRemoved` lalu `PartInstalled`), dan handler yang berjalan di tengah transaksi dapat memanggil operasi lain (R-10).
- **Keputusan:** **Titik commit** = saat seluruh mutasi (`VehicleState`, `InventoryState`, ledger) selesai dan invarian terpenuhi; setelahnya tidak ada rollback. `TransactionalEventBus` (Core) membungkus `EventBus`: selama transaksi event ditahan; `Commit()` mengirimnya FIFO setelah titik commit; `Rollback()` membuangnya. `VehicleAssembly` dan `PartTransferService` memakai bus bungkus yang sama; hanya `PartTransferService` yang memanggil `BeginTransaction`/`Commit`/`Rollback` (CONTRACTS §3.2 TE-1…TE-13, §6.8.4). **Exception safety:** `PartTransferService` memakai `try/finally` bertingkat: lapisan terluar hanya mereset `IsTransactionActive` dan tidak memanggil apa pun yang dapat melempar; pembersihan event (flush/discard) berada di `try/catch` sendiri; rollback state hanya sebelum titik commit; exception asli selalu diteruskan dan exception sekunder hanya dilog. Titik commit (`committed = true`, `CommitSerial++`) dilakukan sebelum pemanggilan apa pun yang dapat melempar. **Semantik pengiriman:** buffer dilepas dari bus **sebelum** pengiriman, semua event dicoba, kegagalan flush tidak membatalkan commit (hasil `Ok` dengan `EventsIncomplete`), dan event yang gagal **tidak pernah dikirim ulang**; kontraknya **at-most-once, best-effort, bukan exactly-once** (TE-9…TE-12). Penanda `dirty` bersumber dari `CommitSerial`, bukan dari event. Seluruh pencatatan pada jalur ini memakai `SafeLog` agar kegagalan logger tidak mengganggu jaminan di atas (D-022).
- **Alasan:** Pengamat selalu melihat state konsisten; transaksi yang dibatalkan tidak meninggalkan jejak; penanda `dirty` hanya untuk perubahan committed.
- **Alternatif ditolak:** (a) event terbit di tengah transaksi (rev 0.3) — bocor state sementara dan jejak pembatalan; (b) `VehicleAssembly` mengembalikan daftar event ke pemanggil — mengubah semua pemanggil dan menyulitkan API; (c) hanya mendokumentasikan bahwa handler boleh melihat `InTransit` — mengandalkan disiplin handler.
- **Konsekuensi:** (+) Handler tidak pernah berjalan di tengah transaksi; jalur korupsi dari handler tertutup; flag transaksi tidak dapat tertinggal `true`; kegagalan flush tidak merusak state; R-10 menyempit. (−) Satu kelas tambahan di Core; menahan event mengalokasi (closure per event; terbatas pada transaksi yang jarang, perlu diukur, TE-6); composition harus hanya memberikan bus bungkus ke kode domain (TE-8); **event dapat hilang** bila `inner.Publish` gagal dan tidak dikirim ulang, sehingga konsumen (mis. `VehicleView`) wajib dapat memulihkan keadaannya dari state (R-11); `VehicleAssembly` yang dipakai dengan bus biasa mem-publish segera (hanya untuk tes/alat).

---

## D-022 — Logging best-effort (`SafeLog`) pada jalur exception-safety
- **Persetujuan:** Diusulkan (baru) — menunggu persetujuan pengguna · **Implementasi:** belum diimplementasikan
- **Konteks:** Jaminan exception safety rev 0.6 bergantung pada pencatatan log di blok `catch`. Bila `ILog` ikut melempar: (a) loop flush TE-10 dapat berhenti sebelum mencoba event berikutnya; (b) exception dari logger dapat menggantikan exception asli di `PartTransferService`; (c) reset `IsTransactionActive`/`IsBuffering` dapat terlewati. `ILog` dapat berasal dari Unity layer atau kode pihak ketiga sehingga kontraknya tidak dapat dipaksakan oleh domain.
- **Keputusan:** `SafeLog` (Core, stateless) menelan semua exception dari konstruksi pesan dan pemanggilan `ILog`, dan tidak pernah melempar. Semua pencatatan pada kode domain wajib lewat `SafeLog` (LG-1…LG-8, CONTRACTS §3.1a). **State dulu, log kemudian:** flag hasil dan keamanan (`EventsIncomplete`, `IntegrityFault`, `committed`) ditetapkan sebelum log dipanggil. Blok `catch` pada jalur sensitif hanya menyimpan exception, menyetel flag, dan memanggil `SafeLog`. `Rollback` pada bus tidak memanggil logging sama sekali; pada `Commit`, logging hanya terjadi setelah buffer dilepas (TE-14).
- **Alasan:** Satu mekanisme tunggal yang dapat ditegakkan di titik pemanggilan, tidak bergantung pada implementasi `ILog` mana pun, dan membuat jaminan TE-10, prioritas exception, serta reset flag tidak dapat dibatalkan oleh logger.
- **Alternatif ditolak:** (a) mewajibkan `ILog` tidak melempar — tidak dapat ditegakkan; (b) `try/catch` ad hoc di tiap titik pemanggilan — duplikasi dan mudah terlewat; (c) hanya dekorator `GuardedLog` pada composition — bergantung pada wiring yang benar dan kode domain tetap bisa memanggil `ILog` mentah.
- **Konsekuensi:** (+) Jaminan exception-safety tidak bergantung pada logger; satu aturan sederhana yang dapat ditinjau (TC-L17). (−) Kegagalan logging **ditelan diam-diam** sehingga logger yang rusak sulit terdeteksi (sengaja, LG-6; risiko R-12); `catch (Exception)` ikut menelan kegagalan seperti kehabisan memori pada logging (LG-7); kode domain baru wajib mematuhi LG-2 melalui tinjauan dan tes.

---

## Perubahan dari rancangan awal (jejak revisi)

| Rancangan awal | Keputusan akhir | Sumber |
|---|---|---|
| Banyak asmdef (Diagnostics, Inventory, Economy, …) | Hanya Core, Data, Vehicle (D-002) | Cross-review ChatGPT |
| Klaim EventBus "tanpa alokasi GC" karena struct | Target minim GC + aturan implementasi, klaim wajib diverifikasi (D-008) | Cross-review ChatGPT |
| Target performa sebagai angka tegas | Hipotesis yang diverifikasi Profiler (D-013) | Cross-review ChatGPT |
| Workflow CI GameCI langsung | CI ditunda; gerbang bukti lisensi/secrets (D-014) | Cross-review ChatGPT |
| Definisi memakai ScriptableObject | Definisi JSON (D-006) | Claude (kendala tanpa Editor) |
| Semua kode dapat memakai Unity | Domain bebas Unity, Unity layer terpisah (D-003) | Claude |

## Riwayat revisi dokumen

| Rev | Tanggal | Perubahan | Rujukan |
|---|---|---|---|
| 0.1 | 2026-12-16 | Draf awal Fase 1 | — |
| 0.2 | 2026-12-16 | (1) Validasi ketercapaian: deteksi penghalang-leluhur, pemeriksaan konten, simulasi rakit/bongkar-penuh | CONTRACTS §6.4; ARCHITECTURE §8.2; D-019 |
| 0.2 | 2026-12-16 | (2) Kepemilikan part lintas kendaraan/inventaris lewat `PartLedger`; `AssemblyError.PartNotInTransit` | CONTRACTS §6.1–§6.2, §6.5 (I-4), §6.8; D-018 |
| 0.2 | 2026-12-16 | (3) Batas tanggung jawab `VehicleAssembly` vs `PartTransferService`; rollback/kompensasi; matriks kegagalan | CONTRACTS §6.8; ARCHITECTURE §7.3; D-018 |
| 0.2 | 2026-12-16 | (4) Status keputusan dipisah: Persetujuan vs Implementasi; D-003, D-005, D-006, D-010, D-011, D-012, D-016 diselaraskan (tidak ada yang ditandai Diterima tanpa persetujuan) | Indeks dan status tiap D-xxx |
| 0.2 | 2026-12-16 | (5) EventBus: snapshot dispatch, copy-on-write, delegate, exception, publish bersarang, `IDeferredQueue`; tanpa janji zero GC | CONTRACTS §3.2 (E-1…E-11); ARCHITECTURE §7.2; D-008 |
| 0.2 | 2026-12-16 | (6) Save Android: penulisan aman, recovery `.tmp`/`.bak`, save terputus, single-flight, `saveCounter` | CONTRACTS §7, §4.9; ARCHITECTURE §9.2; D-010 |
| 0.2 | 2026-12-16 | (7) Rencana uji Newtonsoft/IL2CPP/managed stripping/`link.xml` (semua belum terverifikasi) | ARCHITECTURE §15; D-012; OQ-7, OQ-8 |
| 0.2 | 2026-12-16 | (8) Metrik performa: CPU, GPU, RAM, texture, loading, GC; protokol pengukuran | ARCHITECTURE §11; D-013 |
| 0.3 | 2026-12-16 | (A) Validasi save global: `SaveDataValidator`, `SaveDataNormalizer`, keunikan `vehicleId` (I-8) dan `partId` (I-4), format ID (I-9); perbandingan tanggung jawab dengan `VehicleStateValidator` | CONTRACTS §6.5, §6.9; ARCHITECTURE §7.1, §9.2; D-020 |
| 0.3 | 2026-12-16 | (B) Transaksi atomik inventaris↔kendaraan: `IPartCustody` (VehicleAssembly tak mengenal inventaris), tanggung jawab orkestrator, guard transaksi bersarang, tabel rollback, batas transaksi vs save | CONTRACTS §6.1, §6.8; ARCHITECTURE §7.3; D-018 |
| 0.3 | 2026-12-16 | (C) Validasi Install/Remove: `InvalidPartInstance`, OWN-1…OWN-5, penomoran langkah baru, pemetaan invarian → penegak, `TryComputeOrder`, `ValidateAll`, kasus uji valid/mustahil | CONTRACTS §6.2, §6.4, §6.5, §10; D-019 |
| 0.3 | 2026-12-16 | (D) Recovery save Android: WP-1…WP-8, promosi tidak menimpa `.bak` dengan berkas rusak, matriks R1–R12, perilaku pause/quit/penghentian paksa | CONTRACTS §7; ARCHITECTURE §9.2; D-010 |
| 0.3 | 2026-12-16 | (E) Status dokumen: tidak ada keputusan yang diubah menjadi Diterima; D-020 baru berstatus Diusulkan; D-010, D-018, D-019 tetap Diusulkan | Indeks dan status tiap D-xxx |
| 0.4 | 2026-12-16 | (A) Kepemilikan global: batas tanggung jawab `VehicleAssembly` vs `SaveDataValidator`; kasus uji duplikasi antar-slot, antar-kendaraan, inventaris ↔ kendaraan, dalam inventaris, klon, dan tiga lokasi. (`SaveDataValidator` sudah diperkenalkan di 0.3) | CONTRACTS §6.9, §6.9.1, §10.5, §10.8; D-020 |
| 0.4 | 2026-12-16 | (B) Transaksi atomik: definisi titik commit, event hanya dikirim setelah commit, rollback/kompensasi membuang event, `TransactionalEventBus`, risiko sisa R-10 menyempit | CONTRACTS §3.2, §6.8.4–§6.8.7; ARCHITECTURE §7.1–§7.3, §13; D-018, D-021 |
| 0.4 | 2026-12-16 | (C) Graf parent-child dan access blocker: kasus uji valid/invalid tambahan TC-D13…D17, TC-D24…D28 | CONTRACTS §10.1–§10.2; D-019 |
| 0.4 | 2026-12-16 | (D) Status dokumen: tidak ada keputusan yang diubah menjadi Diterima; D-021 baru berstatus Diusulkan; D-010, D-018, D-019, D-020 tetap Diusulkan | Indeks dan status tiap D-xxx |
| 0.5 | 2026-12-16 | (P0) Rollback `InstallFromInventory`/`RemoveToInventory` dilengkapi untuk setiap titik kegagalan: rollback berbasis observasi R1–R4 dengan primitif `IAssemblyRevert` (termasuk melepas kembali part dari `VehicleState` bila `VerifyAgainst` gagal setelah `Install` sukses); verifikasi snapshot; `IntegrityFault` dan tidak ada klaim sukses bila pembalikan/verifikasi gagal; atomisitas `VehicleAssembly` (V-1: urutan validasi → custody → slot → publish, pembalikan custody bila penugasan slot gagal) dan custody/ledger (LD-8); `CommitSerial`; seam injeksi kegagalan | CONTRACTS §6.1, §6.8.1, §6.8.4–§6.8.8, §10.9; ARCHITECTURE §7.3; D-018 |
| 0.5 | 2026-12-16 | (P1) Arah graf `TryComputeOrder`: konvensi sisi `Y → X` = `Y` dilepas lebih dulu, Kahn standar langkah demi langkah, `assemblyOrder` = kebalikan, bukti struktural dikoreksi, penelusuran contoh; tes urutan aktual TC-D30…D41 (termasuk replay dan kontrol negatif arah) | CONTRACTS §6.4, §10.2; ARCHITECTURE §8.2; D-019 |
| 0.5 | 2026-12-16 | (Status) Tidak ada keputusan yang diubah menjadi Diterima; status persetujuan dan implementasi/verifikasi tetap terpisah; semua kasus uji berstatus spesifikasi (belum diimplementasikan, belum dijalankan) | Indeks dan status tiap D-xxx |
| 0.6 | 2026-12-16 | (A) Exception safety `PartTransferService`: `try/finally` bertingkat A/B/C; `IsTransactionActive` selalu direset termasuk bila `events.Commit()`/`Rollback()` melempar; titik commit tidak dapat terpotong; kegagalan `events.Commit()` di tengah pengiriman tidak me-rollback state (`Ok` dengan `EventsIncomplete`); `CommitSerial` menjadi sumber kebenaran `dirty` | CONTRACTS §6.8.3–§6.8.6, §7.2; ARCHITECTURE §7.3, §9.2; D-018, D-021 |
| 0.6 | 2026-12-16 | (B) Exception safety `TransactionalEventBus`: invarian `IsBuffering`/buffer setelah `Commit`/`Rollback` kembali atau melempar; buffer dilepas sebelum pengiriman; semua event dicoba; tanpa pengiriman ulang; semantik at-most-once best-effort, exactly-once tidak dijanjikan; konsumen wajib dapat memulihkan dari state (risiko R-11) | CONTRACTS §3.2 TE-3…TE-13, §6.8.7; ARCHITECTURE §7.2, §8.4, §13; D-021 |
| 0.6 | 2026-12-16 | Tes baru TC-E01…E10, TC-E20…E28, TC-E30…E35 (spesifikasi; belum diimplementasikan, belum dijalankan) | CONTRACTS §10.10 |
| 0.6 | 2026-12-16 | (Status) Tidak ada keputusan yang diubah menjadi Diterima; D-018, D-021 dan lainnya tetap Diusulkan; status persetujuan dan implementasi/verifikasi tetap terpisah | Indeks dan status tiap D-xxx |
| 0.7 | 2026-12-16 | (A) Logging best-effort: `SafeLog` yang tidak pernah melempar; semua log domain lewat `SafeLog`; state dulu, log kemudian; `catch` hanya menyimpan/menyetel flag/`SafeLog`; `Rollback` tidak mencatat; loop TE-10 selalu mencoba semua event walau logger gagal; exception logger tidak dapat menggantikan exception asli maupun menghalangi reset `IsTransactionActive`/`IsBuffering` | CONTRACTS §1, §3.1a, §3.2 (E-8, E-9, DQ-3, TE-10, TE-14), §6.8.4–§6.8.5; ARCHITECTURE §4, §7.2, §7.3, §13 (R-12); D-021, D-022 |
| 0.7 | 2026-12-16 | (B) Tes baru TC-L01…L17 (spesifikasi; belum diimplementasikan, belum dijalankan), termasuk tiga kasus wajib: `inner.Publish` + `ILog.Error` melempar; exception asli + `Rollback` gagal + logger gagal; logger gagal saat flush setelah commit | CONTRACTS §10.11 |
| 0.7 | 2026-12-16 | (Status) Tidak ada keputusan yang diubah menjadi Diterima; D-022 baru berstatus Diusulkan; status persetujuan dan implementasi/verifikasi tetap terpisah | Indeks dan status tiap D-xxx |

## Pertanyaan terbuka (OQ) — rujukan

| ID | Pertanyaan | Dibahas di |
|---|---|---|
| OQ-1 | Versi pasti Unity 6 LTS | Fase 1.5 |
| OQ-2 | Aktivasi lisensi Unity Personal dari HP; secrets; batas menit Actions | Fase 1.5 (D-014) |
| OQ-3 | Skeleton proyek Unity valid tanpa Editor | Fase 1.5 |
| OQ-4 | Newtonsoft di Unity 6 / IL2CPP Android | Fase 1.5–3 (D-012) |
| OQ-5 | `Resources` vs Addressables | Fase 3+ (D-006) |
| OQ-6 | Sumber model 3D kendaraan modular | Fase tersendiri |
| OQ-7 | Perilaku `File.Replace`/`Flush(true)`/`File.Copy` di Android dan saat proses dimatikan | Fase 3 (ARCHITECTURE §15, UA-9; D-010) |
| OQ-8 | Kebutuhan `link.xml` / level managed stripping untuk Newtonsoft dan `UML.Data` | Fase 3 (ARCHITECTURE §15, UA-4/5; D-012) |
| OQ-9 | Perangkat uji acuan untuk kalibrasi H-1…H-10 | Sebelum pengukuran (ARCHITECTURE §11; D-013) |
| OQ-10 | Interval autosave dan batas waktu callback `OnApplicationPause` di Android | Fase 3 (CONTRACTS §7.2b; D-010) |
