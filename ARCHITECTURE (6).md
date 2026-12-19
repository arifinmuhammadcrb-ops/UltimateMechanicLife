# ARCHITECTURE — ULTIMATE MECHANIC LIFE

- Status: **Draft 0.7 (Fase 1, revisi cross-review #6)**
- Tanggal: 2026-12-16
- Perubahan antar-revisi: lihat DECISIONS.md, bagian "Riwayat revisi"
- Dokumen terkait: [CONTRACTS.md](CONTRACTS.md) (kontrak teknis), [DECISIONS.md](DECISIONS.md) (keputusan `D-xxx`)
- **Peringatan:** seluruh kode/kontrak di dokumen ini **belum pernah dikompilasi atau diuji di Unity**. Jangan menganggapnya berfungsi sampai lulus kompilasi (Fase 3).

---

## 1. Tujuan dan Ruang Lingkup

### 1.1 Visi
Simulator mekanik otomotif dan manajemen garasi 3D, singleplayer offline, target **Android** dan **Windows PC**, dibangun dengan **Unity 6 LTS + URP + C#**.

### 1.2 Cakupan Fase 1
- Struktur folder dan modul.
- Arsitektur inti (event, service, ID, save).
- Vehicle Component System (VCS): data model dan aturan pemasangan.
- Alur kerja pengembangan dari HP Android + GitHub.

### 1.3 Di luar cakupan Fase 1 (non-goals)
- Kode implementasi dalam jumlah besar.
- Workflow CI (ditunda ke Fase 1.5, lihat D-014).
- Open world, kamera FPS/TPS, ekonomi, pelanggan, UI final, aset 3D.
- Sistem diagnostik penuh (hanya model data draft, lihat CONTRACTS §4.6).

---

## 2. Prinsip Desain

1. **Sederhana dulu.** Tidak ada modul/abstraksi tanpa kebutuhan nyata.
2. **Data-driven.** Perilaku kendaraan/part berasal dari definisi data, bukan hard-code.
3. **Definition ≠ Runtime State** (D-004). Definisi read-only; state yang berubah dan disimpan terpisah.
4. **Domain bebas Unity** (D-003). Logika inti tidak mereferensikan `UnityEngine`, sehingga bisa diuji tanpa Editor.
5. **Event-driven, bukan polling.** Tidak ada `Update()` per part.
6. **Mobile-first.** Hindari alokasi di jalur panas; semua target performa adalah hipotesis (D-013).
7. **Dapat dikerjakan dari HP.** Definisi berupa JSON yang bisa diedit di Acode; scene/prefab dirakit lewat kode sebisa mungkin (D-006, D-011).
8. **Jujur soal status.** Kode tanpa kompilasi diberi tanda `// Status: UNCOMPILED`.

---

## 3. Lingkungan Pengembangan dan Batasan

| Item | Kondisi |
|---|---|
| Perangkat | Android (RAM ≥ 8 GB, penyimpanan 256 GB) |
| Tools | GitHub, Claude, ChatGPT, GitHub Copilot, Acode |
| Unity Editor | **Belum tersedia** |
| Budget | Tidak ada; hanya tool/aset gratis |

Konsekuensi:
- Kompilasi dan pengujian Unity **belum bisa dilakukan**. Jalur verifikasi dibahas di Fase 1.5 dan Fase 3.
- Scene/prefab/`.meta` sulit dibuat tanpa Editor → lihat §10 dan risiko R-1, R-2.
- Versi pasti Unity 6 LTS (`6000.0.x`) **belum ditetapkan**; ditentukan di Fase 1.5 (OQ-1).

---

## 4. Modul dan Tanggung Jawab

| Modul | Asmdef | Bebas UnityEngine | Bergantung pada | Tanggung jawab |
|---|---|---|---|---|
| **Core** | `UML.Core` | Ya (`noEngineReferences`) | — | `IEventBus`/`EventBus`, `IServiceRegistry`/`ServiceRegistry`, aturan ID (`IdRules`), `ILog`, `SafeLog` (logging best-effort yang tidak pernah melempar), `ValidationIssue`, `IDeferredQueue`/`DeferredQueue`, `TransactionalEventBus` |
| **Data** | `UML.Data` | Ya | Core | Model definisi (`VehicleDefinition`, `PartDefinition`, …), model state (`VehicleState`, `PartInstance`, …), `IDefinitionCatalog`, `SaveData` |
| **Vehicle** | `UML.Vehicle` | Ya | Core, Data | `VehicleAssembly` (pasang/lepas + validasi), `IPartCustody`/`PartLedger` (kepemilikan part), `PartTransferService` (transaksi inventaris ↔ kendaraan), `VehicleFactory`, validator definisi/ketercapaian/state, `SaveDataValidator` + `SaveDataNormalizer` (gerbang validasi global save), event `PartInstalled`/`PartRemoved`/`PartTakenFromInventory`/`PartStoredInInventory` |
| **Unity layer** | *(tanpa asmdef; masuk `Assembly-CSharp`)* | Tidak | Semua modul di atas | Bootstrap, `ContentLoader` (JSON→catalog), `SaveService` (I/O + serialisasi), `UnityLog`, `VehicleView`, UI, input, pemanggil `DeferredQueue.Drain()` di akhir frame |
| Test | `UML.Tests.EditMode` *(Fase 3)* | Tidak | Core, Data, Vehicle | Pengujian EditMode; satu-satunya asmdef tambahan yang diizinkan selain tiga modul di atas |

Catatan:
- **Hanya tiga asmdef gameplay/domain** di awal: Core, Data, Vehicle (D-002).
- Kode yang menyentuh Unity (MonoBehaviour, `Resources`, `Application.persistentDataPath`, serializer) **hanya** ada di Unity layer (D-003).
- Unity layer tidak memakai asmdef dulu; `Assembly-CSharp` otomatis mereferensikan asmdef yang `autoReferenced`. Ini mengurangi file konfigurasi yang harus dibuat tanpa Editor.

### 4.1 Modul masa depan (belum dibuat)

Inventory, Diagnostics, Economy, Customers, Upgrades, Restoration. Satu modul baru boleh dibuat **hanya jika**:
1. Ada kode nyata yang membutuhkannya (bukan antisipasi).
2. Keputusannya dicatat di DECISIONS.md.
3. Mengikuti aturan dependensi §5.

Sebelum itu, model datanya boleh ada sebagai draft di `UML.Data` (contoh: `InventoryState`, `FaultDefinition`), sedangkan logikanya menunggu modul masing-masing.

---

## 5. Aturan Dependensi

```
          ┌──────────────────────────────────────┐
          │ Unity layer (Assembly-CSharp)        │  Bootstrap, Content, Save,
          │ Views, UI, Input, Logging            │  Views, UI
          └───────┬──────────────┬───────────────┘
                  │              │
                  ▼              ▼
            ┌──────────┐   ┌──────────┐
            │ Vehicle  │──▶│   Data   │
            └────┬─────┘   └────┬─────┘
                 │              │
                 └──────┬───────┘
                        ▼
                   ┌──────────┐
                   │   Core   │
                   └──────────┘
```

Aturan (DR = Dependency Rule):

- **DR-1** Core tidak bergantung pada modul lain.
- **DR-2** Data boleh bergantung pada Core saja.
- **DR-3** Vehicle boleh bergantung pada Core dan Data saja.
- **DR-4** Unity layer boleh bergantung pada semua modul; **tidak ada modul yang boleh bergantung pada Unity layer** (UI selalu di lapisan teratas).
- **DR-5** Modul gameplay masa depan boleh bergantung pada Core dan Data; ketergantungan pada Vehicle hanya bila dibutuhkan dan tanpa membentuk siklus. Dua modul gameplay **tidak** saling mereferensikan; komunikasi lewat `IEventBus` atau interface yang berada di Core/Data.
- **DR-6** Dilarang circular dependency. Pelanggaran = bug arsitektur dan harus diperbaiki sebelum merge.
- **DR-7** Domain (Core/Data/Vehicle) tidak memakai `UnityEngine`, `UnityEditor`, `Debug.Log`, `Resources`, `MonoBehaviour`, `ScriptableObject`, `JsonUtility`.

---

## 6. Struktur Folder

```
(repo root)
├─ docs/
│   ├─ ARCHITECTURE.md
│   ├─ CONTRACTS.md
│   └─ DECISIONS.md
├─ Assets/
│   └─ _Project/
│       ├─ Scripts/
│       │   ├─ Core/        UML.Core.asmdef
│       │   ├─ Data/        UML.Data.asmdef
│       │   ├─ Vehicle/     UML.Vehicle.asmdef
│       │   └─ Unity/       (tanpa asmdef)
│       │       ├─ Bootstrap/
│       │       ├─ Content/
│       │       ├─ Save/
│       │       ├─ Views/
│       │       ├─ UI/
│       │       └─ Logging/
│       ├─ Resources/
│       │   └─ Definitions/
│       │       ├─ vehicles/
│       │       ├─ parts/
│       │       ├─ tools/
│       │       └─ faults/
│       ├─ Scenes/          (dibuat di Editor, Fase 3)
│       ├─ Prefabs/
│       ├─ Art/
│       ├─ Audio/
│       └─ Settings/        (URP asset, dibuat di Editor)
├─ Packages/manifest.json
├─ ProjectSettings/
└─ .github/             (workflow CI baru dibuat di Fase 1.5)
```

Aturan penempatan file:
- Satu file C# = satu tipe publik utama; nama file = nama tipe.
- Namespace mengikuti asmdef: `UML.Core`, `UML.Data`, `UML.Vehicle`; Unity layer memakai `UML.Unity.*`.
- Definisi konten: satu definisi per file JSON di `Resources/Definitions/<jenis>/<id>.json` (lihat CONTRACTS §5).
- Folder `Library/`, `Temp/`, `Obj/`, `Builds/`, `Logs/`, `UserSettings/` tidak di-commit (`.gitignore` dibuat bersama bootstrap proyek, bukan di Fase 1).

---

## 7. Arsitektur Runtime

### 7.1 Composition root (Bootstrap)

Tidak ada scene Bootstrap yang dirakit manual. Unity layer memakai `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]` pada satu kelas statis (D-011):

1. Buat `UnityLog` (implementasi `ILog`), `EventBus` yang dibungkus `TransactionalEventBus` (hanya bus bungkus ini yang diberikan ke kode domain), `DeferredQueue`, `ServiceRegistry`.
2. `ContentLoader` memuat semua JSON dari `Resources/Definitions`, membangun `DefinitionCatalog`, menjalankan `VehicleDefinitionValidator` (struktur, konten, dan simulasi ketercapaian; CONTRACTS §6.4). Gagal validasi → log error, game tidak lanjut ke garasi.
3. `SaveService` memuat save (atau membuat game baru) → `SaveData`, lalu `SaveDataNormalizer` dan `SaveDataValidator` (struktur, `vehicleId`/`partId` unik di seluruh save, per-kendaraan, inventaris; menghasilkan `PartLedger`; CONTRACTS §6.9). Save yang tidak valid tidak dimuat sebagian.
4. Buat `VehicleAssembly` (dengan `IPartCustody` dan `TransactionalEventBus`) untuk tiap kendaraan aktif dan satu `PartTransferService` (yang mengendalikan `TransactionalEventBus`).
5. Daftarkan service ke `ServiceRegistry`; buat satu GameObject root `DontDestroyOnLoad`.
6. Muat scene garasi (jika sudah ada).

`ServiceRegistry` hanya dipakai di composition root dan kelas Unity layer. **Kode domain menerima dependensi lewat constructor** dan tidak pernah memanggil registry (D-009).

### 7.2 EventBus

- Instance (bukan static), dibuat sekali oleh Bootstrap.
- Event berupa **`readonly struct`** berisi ID dan nilai primitif, tanpa referensi objek besar.
- **Tidak ada janji zero GC.** Target: *minim alokasi yang berasal dari EventBus itu sendiri*. Alokasi di dalam handler, di `ILog`, dan pada jalur exception tidak termasuk. `struct` saja **tidak** menjamin bebas alokasi (D-008); klaim tetap hipotesis (H-4, H-10) sampai dibuktikan Unity Profiler.
- Perilaku yang wajib dipatuhi implementasi (rinci: CONTRACTS §3.2, E-1…E-11):
  - **Snapshot dispatch:** `Publish` membaca referensi array handler **satu kali** di awal dan mengiterasi snapshot itu dengan `for`.
  - **Copy-on-write:** `Subscribe`/`Unsubscribe` membuat array baru (alokasi sebanding jumlah handler; hanya saat langganan berubah, ditambah pembuatan kanal pada langganan pertama untuk suatu tipe `T`) lalu menukar referensi. Dispatch yang sedang berjalan tidak terpengaruh. Konsekuensi: handler yang di-unsubscribe **selama** dispatch masih dapat dipanggil sekali lagi pada dispatch itu, jadi handler wajib toleran (mis. memeriksa objek Unity belum di-destroy).
  - **Delegate:** `Action<T>` disimpan di field dan dipakai ulang; tanpa lambda/closure/method-group baru saat subscribe/unsubscribe. Subscribe/unsubscribe hanya di inisialisasi atau `OnEnable`/`OnDisable`.
  - **Exception handler:** ditangkap per handler dan dicatat lewat `SafeLog`; handler lain tetap dipanggil walau logger ikut gagal. Jalur exception boleh mengalokasi.
  - **Publish bersarang:** diproses langsung (rekursif) dengan batas kedalaman `MaxDispatchDepth`; melebihi batas = Error dan event dibuang.
  - **Operasi yang dijadwalkan setelah dispatch:** handler yang perlu memicu operasi domain non-re-entrant (`Install`, `Remove`, transaksi inventaris) memakai `IDeferredQueue.Post(...)`. Unity layer memanggil `Drain()` di akhir frame, setelah dispatch selesai.
  - **Event transaksi:** event yang berasal dari transaksi inventaris ditahan oleh `TransactionalEventBus` sampai titik commit dan dibuang bila rollback (CONTRACTS §3.2 TE-1…TE-13, §6.8.4; D-021). Pengiriman setelah commit bersifat **at-most-once dan best-effort**: buffer dilepas sebelum dikirim, semua event dicoba, kegagalan flush tidak membatalkan commit, dan event yang gagal **tidak dikirim ulang**. **Exactly-once tidak dijanjikan**; konsumen harus dapat memulihkan keadaannya dari state.

### 7.3 Kepemilikan part dan transaksi inventaris

Alur pasang/lepas:

```
Input pemain
  → Unity layer: (opsional) CanInstall/CanRemove untuk menampilkan syarat yang belum terpenuhi
  → progres kerja (durasi dari PartDefinition)                  ← DI LUAR transaksi
  → PartTransferService.InstallFromInventory / RemoveToInventory ← satu panggilan sinkron = satu transaksi
       → IVehicleAssembly.Install / Remove (validasi ulang penuh, atomik) + pembaruan PartLedger
       → event ditahan selama transaksi; TITIK COMMIT; baru kemudian dikirim: PartInstalled / PartRemoved, lalu PartTakenFromInventory / PartStoredInInventory (dibuang bila rollback)
  → VehicleView memperbarui visual
```

**Kepemilikan.** Sebuah `PartInstance` berada di **tepat satu lokasi**: slot kendaraan, inventaris, atau `InTransit` (hanya selama satu transaksi sinkron). Pencatatnya adalah `PartLedger`, indeks `partId → lokasi` di memori yang **diturunkan dari state saat load** (tidak disimpan di save) dan menolak `partId` ganda lintas semua kendaraan dan inventaris (CONTRACTS §6.8, I-4). Penyimpanan part di dunia (drop) belum dimodelkan di Fase 1.

**Batas tanggung jawab** (rinci: CONTRACTS §6.8):

| Komponen | Bertanggung jawab atas | Tidak boleh |
|---|---|---|
| `VehicleAssembly` | Aturan pasang/lepas, mutasi `VehicleState` miliknya sendiri, pembaruan kepemilikan **hanya lewat `IPartCustody`** (slot ↔ `InTransit`), publish `PartInstalled`/`PartRemoved` | Mereferensikan `InventoryState`, `PartTransferService`, atau modul Inventory; memindahkan part antar kendaraan |
| `PartTransferService` | Satu-satunya jalur sah memindahkan `PartInstance` antara inventaris dan kendaraan; rollback/kompensasi bila gagal | Melewati validasi `VehicleAssembly` |
| `PartLedger` | Indeks kepemilikan; deteksi duplikasi (dibangun oleh `SaveDataValidator`) | Disimpan ke save |
| `SaveDataValidator` | Gerbang tunggal validasi save: struktur, metadata, `vehicleId`/`partId` unik global, per-kendaraan (`VehicleStateValidator`), inventaris | Memperbaiki data; memeriksa aturan operasi pasang/lepas |
| Unity layer | Progres kerja, UI, memanggil `PartTransferService`, memanggil `Drain()` | Mengubah state/ledger langsung |
| `SaveService` | Menolak menyimpan bila ada transaksi berjalan atau `IntegrityFault` | Memperbaiki state diam-diam |

Aturan: transaksi bersifat sinkron dalam satu frame, tanpa `await`/coroutine di dalamnya; satu transaksi = satu pemanggilan sinkron, sehingga callback Unity (termasuk `OnApplicationPause`) tidak dapat menyelanya, dan `SaveService` tetap menolak save bila `InTransitCount != 0`, ada transaksi aktif, atau `IntegrityFault`; kegagalan transaksi mengembalikan state kendaraan, inventaris, dan ledger persis seperti sebelum panggilan (D-018). **Titik commit** adalah saat semua mutasi selesai dan invarian terpenuhi; event hanya dikirim setelahnya sehingga pengamat tidak pernah melihat state setengah jadi atau percobaan yang dibatalkan (CONTRACTS §6.8.4, D-021). **Rollback** berbasis observasi state dengan primitif pembalikan internal tanpa event (termasuk melepas kembali part yang sudah terpasang bila kegagalan terjadi sesudah `Install` berhasil), diverifikasi terhadap snapshot; bila pembalikan atau verifikasi gagal, `IntegrityFault` aktif dan **tidak ada klaim rollback sukses** (CONTRACTS §6.8.4, D-018). **Exception safety:** `PartTransferService` memakai `try/finally` bertingkat sehingga `IsTransactionActive` selalu direset (lapisan terluar tidak memanggil apa pun yang dapat melempar), pembersihan event berada di `try/catch` sendiri, dan kegagalan `events.Commit()` setelah titik commit tidak pernah me-rollback state yang committed (hasil `Ok` dengan `EventsIncomplete`); exception asli tidak tertutup exception sekunder (CONTRACTS §6.8.4, D-021). **Logging best-effort:** semua pencatatan pada jalur domain lewat `SafeLog` yang tidak pernah melempar; state (`EventsIncomplete`, `IntegrityFault`, `committed`) ditetapkan **sebelum** log dipanggil, sehingga exception dari logger tidak dapat menghentikan loop flush, menggantikan exception asli, atau menghalangi reset `IsTransactionActive`/`IsBuffering` (CONTRACTS §3.1a LG-1…LG-8, D-022).

---

## 8. Vehicle Component System (VCS)

### 8.1 Konsep

- **VehicleDefinition** menjabarkan sebuah model kendaraan sebagai **pohon slot** (`SlotDefinition`). Slot = titik pemasangan, bukan part.
- **PartDefinition** = jenis part (spesifikasi). **PartInstance** = satu part fisik dengan kondisi sendiri (`condition`, `dirt`).
- **VehicleState** = kendaraan nyata: peta `slotId → PartInstance?` (null = slot kosong).
- Pasang/lepas diatur oleh `VehicleAssembly` dengan aturan deterministik (CONTRACTS §6), bukan oleh UI.

### 8.2 Hubungan antar-slot

- **Parent/child:** part pada slot anak hanya bisa dipasang bila slot induk terisi; part induk hanya bisa dilepas bila semua slot anak kosong (urutan nyata: busi dilepas dulu sebelum mesin).
- **Access blocker** (`accessBlockedBySlotIds`): memasang/melepas part di slot X mensyaratkan slot-slot penghalang kosong (contoh: bumper depan dilepas dulu sebelum radiator).
- Graf prasyarat pelepasan (anak + penghalang) **harus acyclic**; divalidasi saat memuat definisi (CONTRACTS §6.4) agar tidak ada kendaraan yang mustahil dibongkar.
- Ketercapaian divalidasi lebih jauh: tiap slot harus punya part kompatibel di catalog, alat yang disyaratkan harus ada, dan **simulasi rakit-penuh lalu bongkar-penuh** dijalankan dengan `VehicleAssembly` yang sama dengan runtime, sehingga aturan validator dan runtime tidak bisa berselisih (CONTRACTS §6.4, D-019). Konvensi arah graf: sisi `Y → X` berarti `Y` dilepas lebih dulu; urutan bongkar = Kahn standar (tie-break `slotId` ordinal), urutan rakit = kebalikannya; urutan aktual dibuktikan oleh tes replay dan kontrol negatif, bukan hanya deteksi siklus (CONTRACTS §10.2).

### 8.3 Kompatibilitas part
- `category` part harus sama dengan `acceptedCategory` slot.
- `fitmentKey` slot harus tercantum di `fitmentKeys` part (mis. satu jenis busi cocok di banyak slot/kendaraan).
- Kebutuhan alat (`requiredToolIds`) diperiksa terhadap alat yang tersedia pada pemain.

### 8.4 Visual (Unity layer)
- `VehicleView` mendengarkan event dan mengubah visual; ia **tidak** menjadi sumber kebenaran state dan **wajib dapat membangun ulang visual dari state**, karena pengiriman event bersifat at-most-once dan event dapat hilang (CONTRACTS §3.2 TE-12).
- Konvensi: prefab kendaraan berisi anak GameObject dengan nama sama dengan `slotId` sebagai anchor pemasangan.
- `visualKey` (string) pada definisi dipetakan ke prefab oleh registri visual di Unity layer (mekanisme pastinya diputuskan di Fase 2/3; kandidat awal: `Resources`, Addressables nanti).
- Part terlepas yang tampil di dunia memakai object pooling.
- Detail part hanya dimuat untuk kendaraan yang sedang dikerjakan.

---

## 9. Pipeline Konten dan Save

### 9.1 Konten (definisi)
- Format JSON, satu definisi per file, dengan amplop `kind` + `schema` (CONTRACTS §5).
- Dimuat sekali saat Bootstrap oleh `ContentLoader` → `DefinitionCatalog` (read-only selama sesi).
- Alasan JSON, bukan ScriptableObject: dapat diedit dan di-review dari HP/Acode, dapat diuji di luar Unity, diff Git bersih, tidak bergantung GUID/`.meta` (D-006).
- `Resources.LoadAll` dipakai awal karena paling sederhana; kompromi dan rencana migrasi ada di D-006.

### 9.2 Save
- Hanya **state runtime** yang disimpan, dengan ID, tidak pernah objek/asset path (CONTRACTS §7). `PartLedger` tidak disimpan; ia dibangun ulang saat load.
- JSON dengan `schemaVersion` dan `saveCounter` (naik 1 tiap save sukses; dipakai memilih berkas terbaru saat recovery).
- **Gerbang validasi:** semua jalur memuat atau memverifikasi save melewati `SaveDataValidator` (CONTRACTS §6.9). Validator memeriksa keunikan `vehicleId` dan `partId` di seluruh save (kendaraan + inventaris); ia melengkapi, bukan menggandakan, `VehicleStateValidator` yang hanya memeriksa satu kendaraan terhadap definisinya (perbandingan di CONTRACTS §6.5).
- **Penulisan aman:** tulis `.tmp` → baca ulang dan validasi → promosi ke berkas utama dengan cadangan `.bak`. Dirancang agar setiap titik proses berhenti menyisakan minimal satu berkas valid (CONTRACTS §7.2). Belum diuji (OQ-7).
- **Recovery saat load:** `.json`, `.tmp`, `.bak` sama-sama dievaluasi lewat `SaveDataValidator`; dipilih yang `Valid` dengan `saveCounter` tertinggi, dan counter berkas rusak diabaikan. **Berkas valid tidak pernah ditimpa oleh berkas rusak** (aturan WP-1…WP-8, CONTRACTS §7.1a): `.bak` hanya diperbarui dari `.json` yang valid, berkas rusak disalin ke karantina sebelum ditimpa, `.tmp`/`.bak` tidak dihapus sebelum hasil promosi terbukti valid lewat baca ulang. Jika semuanya gagal: tidak ada yang ditimpa, berkas disalin ke karantina, pemain ditawari slot lain (matriks R1–R12 di CONTRACTS §7.3).
- **Single-flight:** hanya satu save/load aktif per slot; permintaan save saat sibuk digabung menjadi satu save lanjutan yang memakai state terbaru (CONTRACTS §7.2a).
- **Save diblokir** bila ada transaksi inventaris berjalan atau `IntegrityFault` (agar tidak menimpa save valid dengan state tak konsisten). Penanda `dirty` bersumber dari `CommitSerial` (andal walau pengiriman event gagal), bukan hanya dari event (CONTRACTS §6.8.6).
- **Pemicu dan pause/stop:** aksi manual, keluar dari garasi, `OnApplicationPause(true)` (save sinkron di dalam callback bila state `dirty`), `OnApplicationQuit` (tidak dijamin dipanggil di Android), serta autosave periodik pada titik aman (interval = hipotesis, ditentukan setelah pengukuran). Penghentian paksa tanpa callback ditangani oleh recovery saat start, bukan oleh save. Tabel perilaku lengkap: CONTRACTS §7.2b.
- Serializer (Newtonsoft.Json via paket `com.unity.nuget.newtonsoft-json`) hanya ada di Unity layer. Keberadaan paket, kompatibilitas IL2CPP, dan managed stripping di Unity 6/Android **belum diverifikasi**; rencana uji di §15 (D-012, OQ-4, OQ-8).

---

## 10. Konsekuensi Tanpa Unity Editor

| Masalah | Strategi |
|---|---|
| Scene/prefab berformat YAML dan merujuk GUID `.meta` | Bootstrap lewat kode; minimalkan aset manual; scene/prefab dibuat sekali di Editor (Fase 3) |
| File dari HP tidak punya `.meta` | `.meta` dibuat Unity saat impor pertama dan **harus di-commit**; script yang dirujuk scene/prefab **jangan** dibuat sebelum ada `.meta` stabil (R-2) |
| Skeleton proyek (`ProjectSettings/`, `Packages/manifest.json`, `ProjectVersion.txt`) | Cara membuat proyek valid tanpa Editor **belum terbukti**; diverifikasi di Fase 1.5 (OQ-3) |
| Tidak ada kompilasi | Domain bebas Unity → kandidat harness `dotnet test` (T-1, D-017); layer Unity tetap tak teruji sampai Fase 3 |
| Aset 3D | Hanya aset gratis/lisensi terbuka; ketersediaan model kendaraan modular adalah risiko terbesar (R-4) |

---

## 11. Target Performa dan Metrik (HIPOTESIS)

Semua angka di bawah adalah **hipotesis awal untuk dikalibrasi**, bukan target kontrak dan bukan jaminan. **Belum ada yang diukur.** Angka diverifikasi/direvisi dengan Unity Profiler pada perangkat Android nyata (Fase 3); setiap revisi dicatat di DECISIONS.md (D-013). Perangkat acuan belum ditetapkan (OQ-9).

### 11.1 Hipotesis dan metrik

| ID | Kategori | Metrik | Hipotesis awal | Cara ukur |
|---|---|---|---|---|
| H-1 | CPU/frame | Frame time total p95 di scene garasi | ≤ ~33,3 ms (30 FPS stabil) | Profiler (development build): p50/p95/worst |
| H-2 | GPU | Segitiga terlihat | ≤ ~150k | Stats / Frame Debugger |
| H-3 | GPU | Draw call / SetPass | Terkendali lewat batching/instancing; batas ditetapkan setelah baseline | Frame Debugger |
| H-4 | GC | Alokasi GC per frame di gameplay garasi (termasuk publish event) | Mendekati nol (bukan jaminan nol) | Profiler → GC Alloc |
| H-5 | CPU | Waktu skrip main thread p95 (termasuk domain: assembly, event, transfer) | ≤ ~10 ms | Profiler Timeline, Profile Analyzer |
| H-6 | GPU | GPU frame time p95 dan perilaku termal pada sesi 15 menit | ≤ ~25 ms; tanpa throttling yang menurunkan performa di bawah H-1 | Profiler GPU / profiler GPU Android; catat suhu |
| H-7 | RAM | Memori total proses dan pertumbuhan managed heap pada sesi 30 menit | Total ≤ ~1,5 GB pada perangkat 4–6 GB; heap managed tidak tumbuh tanpa batas (tanpa kebocoran) | Memory Profiler; `adb shell dumpsys meminfo` |
| H-8 | Texture | Memori texture scene garasi | ≤ ~300 MB; kompresi ASTC; tanpa texture besar tanpa alasan | Memory Profiler |
| H-9 | Loading | Cold start → garasi interaktif; muat + validasi konten per kendaraan (termasuk simulasi D-019); durasi save | ≤ ~10 s; ≤ ~500 ms; ≤ ~100 ms | Marker Profiler / log waktu |
| H-10 | GC | Spike GC dan frekuensi `GC.Collect` saat gameplay serta saat load/save | Tanpa spike GC yang menembus anggaran frame (H-1); `GC.Collect` jarang | Profiler → marker GC.Collect |

### 11.2 Protokol pengukuran
- Build: IL2CPP Release untuk angka akhir; development build hanya untuk profiling dan harus ditandai.
- Perangkat: minimal satu Android kelas menengah, satu kelas bawah, dan Windows.
- Skenario baku 5 menit: bongkar-pasang berulang, buka/tutup inventaris, save/load.
- Catat p50/p95/worst, suhu perangkat, versi build; simpan baseline di repo (folder khusus dibuat nanti).

### 11.3 Praktik default
URP mobile preset, satu directional light, lightmap/baked lighting, LOD kendaraan, atlas tekstur, pooling part lepas, tanpa `Update()` per part, mulai dari **satu garasi** (D-015).

---

## 12. Alur Kerja Pengembangan

### 12.1 Repositori
- GitHub adalah **single source of truth** (D-001): kode, dokumen, definisi konten.
- Branch: `main` (stabil), `dev` (integrasi), `feature/<topik>`.
- Commit pesan singkat berawalan jenis: `docs:`, `feat:`, `fix:`, `chore:`.
- Pekerjaan kode melalui Pull Request; perubahan kontrak/arsitektur wajib menyentuh CONTRACTS.md dan/atau DECISIONS.md di PR yang sama.

### 12.2 Peran tiga AI (pengguna sebagai perantara)
| Peran | Fokus |
|---|---|
| Claude | Arsitektur, desain sistem, penulisan kode inti |
| ChatGPT | Cross-review, alternatif desain, pencarian cacat logika |
| GitHub Copilot | Review PR di repo, konsistensi terhadap CONTRACTS, autocompletion |

Format relay antar-AI (disalin manual oleh pengguna):
```
KONTEKS : isi ARCHITECTURE.md + CONTRACTS.md (versi terbaru di repo) + bagian terkait
TUGAS   : satu hal spesifik
OUTPUT  : file lengkap + path, atau daftar temuan review dengan referensi D-xxx/§
```
Aturan: tidak ada AI yang mengubah kontrak secara diam-diam; setiap perubahan dicatat di DECISIONS.md (D-016).

### 12.3 Status kode
Setiap file C# diawali komentar:
```csharp
// Status: UNCOMPILED (belum diuji di Unity). Hapus baris ini hanya setelah lulus kompilasi + tes.
```

### 12.4 Pengujian
| ID | Pendekatan | Status |
|---|---|---|
| T-1 | Harness `dotnet test` yang meng-*compile* file `Core/Data/Vehicle` sebagai C# murni (LangVersion 9), tanpa lisensi Unity | **Hipotesis**, diverifikasi di Fase 1.5 (D-017) |
| T-2 | Unity EditMode tests (`UML.Tests.EditMode`) | Fase 3 |
| T-3 | Uji manual di perangkat Android | Fase 3 |

Kandidat unit test pertama: urutan validasi pasang/lepas, invarian I-1..I-7, publikasi event, `VehicleFactory`, validator graf slot dan simulasi ketercapaian (§6.4), `PartLedger` (duplikasi `partId`), rollback/kompensasi `PartTransferService` (§6.8), semantik snapshot dispatch EventBus dan `DeferredQueue`, serta matriks recovery save (CONTRACTS §7.3) menggunakan sistem berkas tiruan. Daftar kasus valid dan mustahil yang lengkap ada di CONTRACTS §10 (spesifikasi; belum diimplementasikan, belum dijalankan), termasuk injeksi kegagalan di setiap tahap mutasi transaksi dengan oracle identitas (§10.9), exception safety transaksi dan event (§10.10), serta kegagalan logging (§10.11).

Kompatibilitas bahasa: pakai C# 9 secara konservatif; hindari `record`, `init`, dan *nullable reference annotations* di kode domain (kompatibilitas Unity + harness dotnet).

---

## 13. Risiko dan Pertanyaan Terbuka

### Risiko
| ID | Risiko | Mitigasi |
|---|---|---|
| R-1 | Tanpa Editor, scene/prefab tidak bisa dirakit | Bootstrap lewat kode, pinjam/akses PC sesekali, Fase 3 |
| R-2 | File `.cs`/`.json` dari HP tanpa `.meta`; GUID baru dibuat saat impor pertama dan bisa memecah referensi scene | Commit `.meta` setelah impor pertama; hindari referensi script dari scene sebelum itu |
| R-3 | Kode tak teruji menumpuk | Fase kecil, `UNCOMPILED` marker, harness T-1, Fase 3 integrasi |
| R-4 | Aset model kendaraan modular gratis sulit didapat | Mulai dari model placeholder; riset aset lisensi terbuka di fase tersendiri |
| R-5 | Batas gratis GitHub Actions / lisensi Unity Personal belum terverifikasi | Fase 1.5 dengan gerbang bukti (D-014) |
| R-6 | Klaim performa tanpa data | Semua angka berstatus hipotesis (D-013) |
| R-7 | Perilaku API berkas di Android (`File.Replace`, `Flush(true)`, `Copy`) belum terbukti; save dapat korup bila asumsi salah | Urutan tulis dirancang aman di setiap titik berhenti; uji kill-proses di perangkat (§15, UA-9) |
| R-8 | Newtonsoft di IL2CPP/managed stripping dapat gagal di build (tipe/anggota ter-strip) | Rencana uji §15; `link.xml` bila perlu; keputusan pengganti bila gagal (D-012) |
| R-9 | Transaksi inventaris/ledger menambah kompleksitas dan titik gagal baru | Domain murni yang diuji lewat T-1/T-2 (belum dijalankan); rollback eksplisit; `IntegrityFault` memblokir save (D-018) |
| R-10 | Handler yang memanggil `Install`/`Remove` langsung saat flush event (setelah commit) dapat membuat urutan event sulit diprediksi; korupsi di tengah transaksi sudah tertutup karena event ditahan sampai commit | Aturan E-10, `IDeferredQueue`, transaksi bersarang ditolak, tinjauan kode (CONTRACTS §6.8.7) |
| R-11 | Event pasca-commit dapat hilang bila `inner.Publish` gagal (at-most-once; tidak dikirim ulang), sehingga komponen yang hanya bergantung pada event dapat tertinggal | State adalah sumber kebenaran; `CommitSerial` menjaga `dirty`; `VehicleView` dan konsumen lain dapat membangun ulang dari state; tidak ada klaim exactly-once (CONTRACTS §3.2 TE-12, §6.8.7) |
| R-12 | Kegagalan logging tertelan diam-diam (`SafeLog` tidak dapat melaporkan kegagalannya sendiri), sehingga logger rusak sulit terdeteksi; atau kode domain baru memanggil `ILog` langsung dan melewati jaminan | Sengaja (LG-6); `UnityLog` dijaga sederhana; tinjauan kode dan daftar periksa TC-L17 memastikan semua pencatatan lewat `SafeLog` (CONTRACTS §3.1a, D-022) |

### Pertanyaan terbuka (diselesaikan di Fase 1.5/3)
- **OQ-1** Versi pasti Unity 6 LTS.
- **OQ-2** Jalur aktivasi lisensi Unity Personal untuk CI dari HP; kebutuhan secrets; batas menit GitHub Actions (repo privat vs publik).
- **OQ-3** Cara membuat skeleton proyek Unity valid tanpa Editor.
- **OQ-4** Ketersediaan `com.unity.nuget.newtonsoft-json` di Unity 6 dan perilakunya di build Android (IL2CPP/stripping).
- **OQ-5** `Resources` vs Addressables untuk definisi dan visual.
- **OQ-6** Sumber model 3D kendaraan modular.
- **OQ-7** Perilaku `File.Replace`, `FileStream.Flush(true)`, `File.Copy(overwrite)` pada `persistentDataPath` Android dan pada proses yang dimatikan sistem.
- **OQ-8** Kebutuhan `link.xml`/level managed stripping untuk Newtonsoft dan `UML.Data` pada IL2CPP.
- **OQ-9** Perangkat uji acuan (kelas bawah/menengah) untuk kalibrasi H-1…H-10.
- **OQ-10** Interval autosave dan batas waktu callback `OnApplicationPause` di Android (CONTRACTS §7.2b).

---

## 14. Peta Jalan Fase

| Fase | Isi | Gerbang |
|---|---|---|
| **1** | ARCHITECTURE, CONTRACTS, DECISIONS (dokumen ini) | Persetujuan pengguna |
| **1.5** | Verifikasi persyaratan Unity Personal + GitHub Actions/GameCI, uji aktivasi lisensi, skeleton proyek, harness T-1. CI hanya dibuat bila jalur aktivasi dan secrets **terbukti** | Bukti tertulis di DECISIONS |
| **2** | Implementasi sistem kendaraan pertama (Core, Data, Vehicle sesuai kontrak) | Lulus T-1 (bila terbukti) |
| **3** | Integrasi dan pengujian di Unity (kompilasi, EditMode tests, perangkat Android, profiling, rencana uji Unity 6/Android di §15) | Lulus kompilasi + uji |

Tiap fase menunggu persetujuan pengguna sebelum lanjut.

---

## 15. Rencana Verifikasi Unity 6 / Android (BELUM TERVERIFIKASI)

Tujuan: membuktikan bahwa serialisasi JSON (Newtonsoft) dan penyimpanan berkas bekerja di build nyata. **Seluruh baris berstatus BELUM TERVERIFIKASI; tak satu pun boleh dianggap lulus sebelum dijalankan di Unity Editor atau perangkat nyata.** Pelaksanaan membutuhkan Unity Editor/build (Fase 3, atau Fase 1.5 bila jalur CI terbukti; D-014).

| ID | Uji | Kriteria lulus | Status |
|---|---|---|---|
| UA-1 | Paket `com.unity.nuget.newtonsoft-json` ter-resolve di Unity 6 lewat `Packages/manifest.json` | Tanpa error; versi paket dan versi Unity dicatat | Belum terverifikasi |
| UA-2 | Editor Play mode: round-trip definisi JSON dan `SaveData` (enum sebagai string, `List<T>`, `null`, array string) | Objek hasil baca identik dengan sumber | Belum terverifikasi |
| UA-3 | Build Android Mono vs **IL2CPP** (Release): round-trip yang sama di perangkat nyata | Identik dengan UA-2 | Belum terverifikasi |
| UA-4 | **Managed Stripping Level** (Disabled/Low/Medium/High): jalankan UA-3 pada tiap level | Level terendah yang lulus dicatat; level produksi dipilih dari hasil ini | Belum terverifikasi |
| UA-5 | `link.xml`: jika UA-4 gagal pada level yang dipilih, tambahkan `link.xml` lalu ulangi UA-3/UA-4 | Lulus pada level produksi dengan `link.xml` seminimal mungkin | Belum terverifikasi |
| UA-6 | Batasan AOT/IL2CPP: tidak ada `dynamic`/`Reflection.Emit`; DTO berupa kelas (bukan generik value-type tak terinstansiasi); uji `List<SlotState>`, `string[]`, enum | Tidak ada exception runtime terkait AOT/generik | Belum terverifikasi |
| UA-7 | Build Windows (Mono dan IL2CPP): round-trip yang sama | Identik dengan UA-2 | Belum terverifikasi |
| UA-8 | Ukur biaya: waktu parse konten dan save, alokasi GC saat load/save | Dicatat terhadap H-9 dan H-10 | Belum terverifikasi |
| UA-9 | API berkas Android: `File.Replace`, `FileStream.Flush(true)`, `File.Copy(overwrite)`; hentikan paksa proses (mis. `adb shell am force-stop`) pada tiap titik di matriks recovery (CONTRACTS §7.3) | Tiap titik berhenti menghasilkan load yang sesuai matriks; tidak ada kehilangan save valid | Belum terverifikasi |

**Kandidat `link.xml`** (disarankan lokasi `Assets/_Project/link.xml`; **belum diuji**, dibuat hanya bila UA-4 gagal; nama assembly Newtonsoft di paket harus dicek lebih dulu):

```xml
<linker>
  <assembly fullname="UML.Data" preserve="all"/>
  <assembly fullname="Newtonsoft.Json" preserve="all"/>
</linker>
```

Catatan: domain engine-free (D-003) tidak dapat memakai atribut `[Preserve]` (`UnityEngine.Scripting`), sehingga `link.xml` adalah mekanisme pelestarian bila dibutuhkan.

**Jika UA-3 s.d. UA-6 gagal dan tidak dapat diperbaiki dengan `link.xml`:** diperlukan keputusan baru (D-xxx) memilih antara `JsonUtility` dengan DTO adaptor di Unity layer, serializer lain, atau format tulis tangan. Tidak ada pilihan yang diambil sekarang.
