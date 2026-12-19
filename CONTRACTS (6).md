# CONTRACTS — ULTIMATE MECHANIC LIFE

- Versi kontrak: **0.7 (draft, Fase 1, revisi cross-review #6)**
- Tanggal: 2026-12-16
- Dokumen terkait: [ARCHITECTURE.md](ARCHITECTURE.md), [DECISIONS.md](DECISIONS.md)
- **Peringatan:** blok C# di dokumen ini adalah **spesifikasi (bentuk API)**, bukan kode final, dan **belum pernah dikompilasi**. Implementasi mengikuti spesifikasi ini di Fase 2.
- Perubahan kontrak wajib: (1) diubah di dokumen ini, (2) dicatat di §9 Riwayat, (3) dicatat di DECISIONS.md bila menyangkut keputusan arsitektur.

---

## 1. Konvensi Umum

- **Assembly/namespace:** `UML.Core`, `UML.Data`, `UML.Vehicle` (domain, bebas UnityEngine). Kode Unity layer memakai namespace `UML.Unity.*` dan tidak dibahas di sini kecuali antarmuka ke domain.
- **Bahasa:** C# 9 konservatif. Tanpa `record`, `init`, atau anotasi nullable reference. "Boleh null" didokumentasikan di komentar kontrak.
- **Penamaan model data:** field publik **camelCase** agar nama properti JSON identik dengan nama field. Tipe/metode memakai PascalCase.
- **Koleksi:** model definisi memakai array (`string[]`) dan dianggap *immutable by convention*; model state memakai `List<T>` (mutable). Setelah dimuat, **koleksi tidak boleh null** (loader menormalkan `null` → kosong).
- **Enum** diserialisasi sebagai **nama string**. Nilai enum hanya boleh **ditambah di akhir**, tidak diubah atau dihapus tanpa migrasi.
- **Error handling:**
  - Pelanggaran aturan gameplay → mengembalikan hasil (`AssemblyResult`), **tidak** melempar exception.
  - Kesalahan pemrograman (argumen null, state tidak konsisten) → `ArgumentException`/`InvalidOperationException`.
- **Threading:** semua API domain hanya dipakai dari **main thread** (tidak thread-safe).
- **Logging:** pada jalur domain, pencatatan selalu **best-effort** lewat `SafeLog` (§3.1a) dan tidak pernah melempar. Frasa "dilog", "dicatat", dan "log Error" di seluruh kontrak ini berarti `SafeLog`.
- **Waktu/tanggal:** string ISO-8601 UTC (`"2026-12-16T09:30:00Z"`).
- **Angka:** `float` untuk kondisi/massa, `int` untuk harga dan jumlah.

---

## 2. Aturan ID

### 2.1 ID definisi (string stabil)

- Pola: `^[a-z][a-z0-9_]*(\.[a-z0-9_]+)*$`, panjang maksimum **64**.
- Hanya huruf kecil, angka, `_` dan `.` sebagai pemisah namespace.
- Awalan jenis (disarankan dan dipakai pada konten Fase 1):

| Jenis | Awalan | Contoh |
|---|---|---|
| Kendaraan | `vehicle.` | `vehicle.sedan_basic` |
| Part | `part.<kategori>.` | `part.engine.i4_1500` |
| Alat | `tool.` | `tool.wrench_set` |
| Fault | `fault.` | `fault.overheating` |
| Fitment key | `fit.` | `fit.spark_plug_14mm` |

- **Slot ID** memakai pola yang sama dan **unik dalam satu `VehicleDefinition`** (bukan global). Contoh: `engine_bay.radiator`. Slot dirujuk global sebagai pasangan (`vehicleDefinitionId`, `slotId`).
- **Immutable setelah dirilis/dipakai save.** Mengganti nama ID = perubahan yang merusak save → wajib langkah migrasi (§7.5) dan catatan di DECISIONS.md.
- Nama file konten = `<id>.json` (divalidasi loader).

### 2.2 ID instance runtime (GUID string)

- Format: GUID huruf kecil **32 heksadesimal tanpa tanda hubung** (`Guid.NewGuid().ToString("N")`). Contoh: `3f2a9c1e5b7d4a08b1c2d3e4f5a6b7c8`.
- Dipakai untuk `VehicleState.vehicleId` dan `PartInstance.partId`.
- Unik di **seluruh save** (kendaraan + inventaris) — lihat invarian I-4.
- Dibuat hanya lewat `IdRules.NewInstanceId()`.

---

## 3. Kontrak Core (`UML.Core`)

### 3.1 Logging dan validasi

```csharp
namespace UML.Core
{
    public interface ILog
    {
        void Info(string message);
        void Warn(string message);
        void Error(string message);
    }

    public enum IssueSeverity { Warning, Error }

    // Hasil validasi tanpa exception. Daftar kosong = valid (tanpa Error).
    public readonly struct ValidationIssue
    {
        public IssueSeverity Severity { get; }
        public string Code { get; }     // lihat tabel kode di §6.4 dan §6.5
        public string Path { get; }     // mis. "vehicle.sedan_basic/slots/engine_bay.radiator"
        public string Message { get; }  // pesan untuk developer/log
        public ValidationIssue(IssueSeverity severity, string code, string path, string message);
    }

    public static class IdRules
    {
        public const int MaxDefinitionIdLength = 64;
        public static bool IsValidDefinitionId(string id);   // pola §2.1
        public static string NewInstanceId();                // GUID "N" huruf kecil
        public static bool IsValidInstanceId(string id);     // 32 hex huruf kecil
    }
}
```

### 3.1a Logging best-effort (`SafeLog`)

Pencatatan log tidak boleh dapat mengubah alur kontrol, hasil, atau exception pada jalur yang sensitif terhadap exception (flush event, transaksi, rollback). Karena `ILog` dapat berasal dari kode pihak ketiga atau Unity layer dan kontraknya tidak dapat dipaksakan oleh domain, domain **tidak** mengandalkan `ILog` untuk tidak melempar.

```csharp
namespace UML.Core
{
    // Pembungkus stateless (tanpa state global). Tidak pernah melempar ke pemanggil.
    public static class SafeLog
    {
        public static void Info(ILog log, string message);
        public static void Warn(ILog log, string message);
        public static void Error(ILog log, string message);
        // Membangun pesan DI DALAM blok terjaga: exception dari exception.Message/ToString() ikut tertelan.
        public static void Error(ILog log, string context, Exception exception);
    }
}
```

Aturan:
- **LG-1** `SafeLog` membungkus **konstruksi pesan dan pemanggilan `ILog`** dalam satu blok yang menelan **semua** exception (`catch (Exception)`), dan tidak pernah melemparkannya ke pemanggil. `log == null` → no-op.
- **LG-2** Semua pencatatan pada kode domain (Core, Data, Vehicle) **wajib** lewat `SafeLog`; memanggil `ILog` langsung pada jalur domain dilarang. Berlaku khususnya untuk: isolasi handler `EventBus` (E-8, E-9), `DeferredQueue` (DQ-3), `TransactionalEventBus` (TE-10), dan lapisan A/B/C `PartTransferService` (§6.8.4).
- **LG-3** **State dulu, log kemudian.** Setiap penugasan yang memengaruhi hasil atau keamanan (`EventsIncomplete`, `IntegrityFault`, pencatatan exception pertama/sekunder, `committed`) dilakukan **sebelum** memanggil `SafeLog`. Hasil tidak pernah bergantung pada keberhasilan logging.
- **LG-4** Blok `catch` pada jalur sensitif hanya berisi: (a) menyimpan exception (bila perlu), (b) menyetel flag/state, (c) memanggil `SafeLog`. Tidak ada pekerjaan lain yang dapat melempar di dalam `catch`.
- **LG-5** Kegagalan logging **tidak** menghentikan loop (TE-10, E-8, DQ-3), **tidak** menggantikan exception asli, **tidak** mengubah `AssemblyResult`/`TransferResult`, dan **tidak** mencegah reset `IsTransactionActive`, `IsBuffering`, atau pengosongan buffer.
- **LG-6** `SafeLog` tidak mencatat kegagalannya sendiri dan tidak mencoba ulang (tidak ada rekursi ke logging). Kegagalan logging tidak dapat dilaporkan dan **ditelan**; ini sengaja.
- **LG-7** Cakupan: `catch (Exception)` juga menelan kegagalan seperti kehabisan memori pada logging. Kegagalan fatal proses (mis. stack overflow) di luar jangkauan kontrak ini.
- **LG-8** `SafeLog` hanya dipakai pada jalur kesalahan atau jarang; bukan jalur per-frame. Implementasi `ILog` di Unity layer (`UnityLog`) sebaiknya tidak melempar, tetapi domain tidak bergantung pada hal itu.

### 3.2 EventBus dan DeferredQueue

```csharp
namespace UML.Core
{
    public interface IEventBus
    {
        void Subscribe<T>(Action<T> handler) where T : struct;
        void Unsubscribe<T>(Action<T> handler) where T : struct;
        void Publish<T>(T evt) where T : struct;
    }

    public sealed class EventBus : IEventBus
    {
        public const int MaxDispatchDepth = 8;
        public EventBus(ILog log);
        // false secara default; true di unit test agar exception handler tidak tertelan (lihat E-8).
        public bool ThrowOnHandlerException { get; set; }
        // implementasi: kanal per tipe T (Dictionary<Type, ...> dengan typeof(T)),
        // handler disimpan sebagai array Action<T>[] copy-on-write.
    }

    // Antrian operasi yang dijalankan SETELAH dispatch, di akhir frame.
    public interface IDeferredQueue
    {
        void Post(Action action);      // ArgumentNullException bila null
    }

    public sealed class DeferredQueue : IDeferredQueue
    {
        public DeferredQueue(ILog log);
        public void Post(Action action);
        public int Drain();            // dipanggil Unity layer di akhir frame; mengembalikan jumlah aksi yang dijalankan
    }

    // Pembungkus IEventBus untuk transaksi: menahan event sampai commit, membuangnya saat rollback.
    public sealed class TransactionalEventBus : IEventBus
    {
        public TransactionalEventBus(IEventBus inner, ILog log);
        public bool IsBuffering { get; }
        public void BeginTransaction();   // InvalidOperationException bila sudah buffering
        public void Commit();             // melepas buffer, lalu meneruskan ke inner secara FIFO; mencoba semua event; tanpa pengiriman ulang (TE-3, TE-10…TE-12)
        public void Rollback();           // membuang semua event tertahan tanpa mengirim
        // Subscribe/Unsubscribe diteruskan langsung ke inner.
        // Publish: bila IsBuffering -> ditahan; bila tidak -> langsung ke inner.
    }
}
```

Aturan perilaku EventBus:

- **E-1 Instance, bukan static.** Satu `EventBus` dibuat Bootstrap dan diberikan lewat constructor. Tes membuat instance sendiri.
- **E-2 Sinkron, main thread.** `Publish` memanggil handler saat itu juga, sesuai urutan subscribe.
- **E-3 Snapshot dispatch.** `Publish` membaca referensi array handler **satu kali** di awal, lalu mengiterasi snapshot itu dengan `for`. `Subscribe`/`Unsubscribe` selama dispatch tidak memengaruhi dispatch yang sedang berjalan, hanya dispatch berikutnya. Konsekuensi eksplisit: (a) handler yang di-unsubscribe selama dispatch **masih dapat dipanggil sekali lagi** pada dispatch itu; (b) handler yang di-subscribe selama dispatch **tidak** dipanggil pada dispatch itu. Handler wajib toleran terhadap (a) (mis. memeriksa objek Unity belum di-destroy).
- **E-4 Copy-on-write dan alokasi.** `Subscribe`/`Unsubscribe` mengalokasi array baru berukuran jumlah handler (±1) lalu menukar referensi; kanal untuk suatu `T` dibuat (sekali) pada `Subscribe` pertama untuk `T` itu. `Publish` sendiri tidak mengalokasi pada jalur normal (tidak ada handler yang melempar exception).
- **E-5 Tanpa boxing.** Tidak ada cast event ke `object`/interface pada `Publish`; tidak memakai `params`, LINQ, atau string concat di jalur publish.
- **E-6 Delegate di-cache.** Pemanggil menyimpan `Action<T>` di field dan memakai instance yang sama. Delegate yang setara (target dan metode sama) dianggap sama oleh `Unsubscribe`, tetapi membuat delegate baru mengalokasi dan dilarang di jalur panas. Subscribe/unsubscribe bukan operasi jalur panas.
- **E-7 Subscribe ganda** dengan delegate setara diabaikan (tidak dipanggil dua kali).
- **E-8 Exception handler.** Setiap handler dibungkus try/catch; exception disimpan (bila perlu), lalu dicatat lewat `SafeLog.Error` (menyebut tipe event), dan handler berikutnya tetap dipanggil **walau `SafeLog`/`ILog` gagal** (LG-1, LG-5). Bila `ThrowOnHandlerException == true`, exception pertama dilempar ulang **setelah** semua handler selesai. Blok try/catch tanpa exception tidak mengalokasi; jalur exception (objek exception, string log) boleh mengalokasi.
- **E-9 Publish bersarang.** Diproses langsung (rekursif, depth-first). Kedalaman melebihi `MaxDispatchDepth` → `SafeLog.Error` dan event dibuang (tidak ada handler dipanggil).
- **E-10 Operasi yang dijadwalkan setelah dispatch.** Handler **tidak boleh** memanggil `Install`/`Remove`, `PartTransferService`, atau menyimpan save pada kendaraan **mana pun** (pada kendaraan yang sedang mempublikasikan event, V-5 melempar; pada kendaraan lain tidak ada deteksi otomatis, lihat §6.8.7). Operasi semacam itu dijadwalkan dengan `IDeferredQueue.Post(...)` dan baru berjalan saat `Drain()`.
- **E-11 Klaim GC.** Tidak ada janji zero GC. Target: *minim alokasi yang berasal dari EventBus itu sendiri*. Alokasi di dalam handler, `ILog`, dan jalur exception tidak termasuk. Status klaim: hipotesis (H-4, H-10) sampai dibuktikan Profiler.

Aturan DeferredQueue:

- **DQ-1** FIFO, main thread. `Post` mengalokasi hanya bila pemanggil membuat `Action` baru; bukan jalur panas.
- **DQ-2** `Drain` hanya memproses aksi yang sudah ada saat `Drain` dimulai; aksi yang diposting selama `Drain` dijalankan pada `Drain` berikutnya (mencegah loop tak berujung).
- **DQ-3** Exception per aksi ditangkap dan dicatat lewat `SafeLog.Error`; aksi berikutnya tetap dijalankan **walau logging gagal** (LG-5).
- **DQ-4** Domain tidak memanggil `Drain`; hanya Unity layer (akhir frame) atau tes.

Aturan `TransactionalEventBus`:

- **TE-1** Hanya pemilik transaksi (`PartTransferService`, §6.8) yang memanggil `BeginTransaction`/`Commit`/`Rollback`. Kode domain lain (mis. `VehicleAssembly`) hanya memanggil `Publish` pada bus yang diberikan.
- **TE-2** Event yang ditahan **tidak terlihat oleh pengamat mana pun** sebelum `Commit`. Urutan keluar = urutan masuk (FIFO).
- **TE-3** **Urutan `Commit`:** (1) bila `IsBuffering == false` → `InvalidOperationException` (TE-5); (2) **lepaskan** buffer: `pending = buffer`, `buffer = kosong`, `IsBuffering = false` (tiga penugasan sederhana yang dilakukan **sebelum** pengiriman pertama dan tidak dapat gagal); (3) kirim isi `pending` secara FIFO ke `inner`, dengan aturan TE-10; (4) setelah semua dicoba, lempar ulang exception pertama bila ada.
- **TE-4** `Rollback` melepas buffer dengan cara yang sama (`pending = buffer`, `buffer = kosong`, `IsBuffering = false`), membuang `pending` tanpa mengirim apa pun, dan tidak melempar kecuali TE-5.
- **TE-5** `Commit`/`Rollback` saat `IsBuffering == false` → `InvalidOperationException` **tanpa mengubah apa pun**. `BeginTransaction` saat `IsBuffering == true` → `InvalidOperationException` **tanpa mengubah** buffer yang ada (buffer itu milik pemilik transaksi sebelumnya dan tidak boleh terbuang oleh pemanggil kedua).
- **TE-6** Menahan event mengalokasi (mis. satu closure per event). Diterima karena transaksi adalah aksi pemain yang jarang dengan paling banyak beberapa event, bukan jalur per-frame; tetap diukur (H-4, H-10). Bila penahanan itu sendiri melempar (mis. kehabisan memori), event **tidak** tersimpan dan exception dilempar ke pemanggil `Publish` (di dalam transaksi: kegagalan sebelum titik commit, §6.8.4).
- **TE-7** Exception handler saat flush ditangani `inner` (E-8) dan **tidak membatalkan** commit.
- **TE-8** Composition root hanya memberikan bus transaksional kepada kode domain; referensi ke `inner` tidak boleh dipakai untuk mem-publish event domain (agar tidak melewati buffer).
- **TE-9** **Invarian status:** setelah `Commit()` atau `Rollback()` kembali **atau melempar**, `IsBuffering == false` dan buffer kosong. Tidak ada jalur yang meninggalkan bus dalam keadaan buffering, kecuali `BeginTransaction` yang ditolak karena sudah buffering (TE-5), yang memang tidak mengubah apa pun.
- **TE-10** **Kegagalan di tengah flush:** `Commit` mencoba **setiap** event di `pending` secara terpisah (try/catch per event). Bila `inner.Publish` melempar untuk satu event (mode `ThrowOnHandlerException`, kehabisan memori, atau bug), blok `catch` melakukan **hanya**: (a) menyimpan exception bila ini yang **pertama**, lalu (b) memanggil `SafeLog.Error` (menyebut tipe event) yang **tidak pernah melempar** (LG-1, LG-4). Karena itu event berikutnya **selalu tetap dicoba**, termasuk bila logger gagal. Setelah loop selesai, exception **pertama** dilempar ulang; exception berikutnya hanya dicatat. Event yang sudah terkirim **tidak** ditarik kembali.
- **TE-11** **Tanpa pengiriman ulang:** karena buffer dilepas sebelum pengiriman (TE-3), sebuah event tidak pernah dikirim ulang oleh `Commit` berikutnya maupun oleh percobaan ulang. `Commit()` kedua → TE-5. Tidak ada mekanisme retry otomatis. Event yang gagal dikirim dianggap **hilang**.
- **TE-12** **Semantik pengiriman: at-most-once, best-effort. Exactly-once TIDAK dijanjikan.** Bus tidak dapat menjamin: (a) event dapat hilang bila `inner.Publish` melempar sebelum menjangkau handler; (b) bila `inner.Publish` melempar di tengah dispatch, sebagian handler mungkin sudah menerima event dan sisanya tidak, dan efek samping handler tidak dapat dibatalkan; (c) tidak ada pengiriman ganda yang disebabkan bus ini. Karena itu konsumen yang membutuhkan keandalan **tidak boleh** bergantung pada event saja; mereka harus dapat membangun ulang keadaannya dari state (isi kendaraan/inventaris) atau dari penghitung berbasis state seperti `PartTransferService.CommitSerial` (§6.8.6).
- **TE-13** Publish yang dilakukan handler saat flush berjalan langsung ke `inner` (karena `IsBuffering == false`) dan tidak masuk `pending`; urutannya dapat tersisip di antara event yang sedang dikirim, dan tidak ada jaminan urutan antara event handler dan sisa `pending`.
- **TE-14** **Logging tidak boleh mengganggu invarian bus.** Tidak ada pemanggilan logging sebelum buffer dilepas (TE-3 langkah 2), sehingga invarian TE-9 (`IsBuffering == false`, buffer kosong) berlaku sebelum kode yang dapat gagal mana pun. `Rollback` **tidak memanggil logging sama sekali**. Pada `Commit`, logging hanya terjadi di dalam loop TE-10, setelah pelepasan buffer, lewat `SafeLog`.

Aturan event (berlaku untuk semua event):
- Nama **kata kerja lampau** (`PartInstalled`).
- `readonly struct` berisi ID (string) dan primitif; **bukan** referensi ke `PartInstance`/`VehicleState`.
- Dipublikasikan **setelah** perubahan state berhasil dan konsisten (post-commit). Event yang berasal dari transaksi inventaris baru terlihat pengamat **setelah titik commit transaksi** (§6.8.4, TE-2).
- Tidak ada event untuk validasi yang gagal.

### 3.3 ServiceRegistry

```csharp
namespace UML.Core
{
    public interface IServiceRegistry
    {
        void Register<T>(T service) where T : class;   // InvalidOperationException jika T sudah terdaftar
        bool TryGet<T>(out T service) where T : class;
        T Get<T>() where T : class;                    // InvalidOperationException jika tidak ada
    }

    public sealed class ServiceRegistry : IServiceRegistry { }
}
```

Aturan:
- **S-1** Instance (bukan static), dibuat di composition root.
- **S-2** Hanya composition root dan Unity layer yang boleh memanggil registry. **Kode domain tidak pernah** memanggil registry; dependensi disuntik lewat constructor.
- **S-3** Registrasi ganda untuk tipe yang sama = kesalahan.
- **S-4** Registry hanya menyimpan service (tidak menyimpan data game).

---

## 4. Kontrak Data (`UML.Data`)

### 4.1 Enum

```csharp
namespace UML.Data
{
    // Hanya tambah di akhir. Diserialisasi sebagai nama string.
    public enum PartCategory
    {
        Engine, Transmission, Brake, Suspension, Body,
        Cooling, Electrical, Wheel, Exhaust, Interior, Other
    }
}
```

### 4.2 SlotDefinition

```csharp
[Serializable]
public sealed class SlotDefinition
{
    public string slotId;                    // unik dalam kendaraan, pola §2.1
    public string displayName;
    public string parentSlotId;              // null = slot akar
    public PartCategory acceptedCategory;
    public string fitmentKey;                // mis. "fit.sedan_basic.hood"
    public string[] accessBlockedBySlotIds;  // slot yang HARUS kosong untuk memasang/melepas di slot ini
    public string defaultPartDefinitionId;   // null = kosong pada kendaraan stock
}
```

### 4.3 VehicleDefinition

```csharp
[Serializable]
public sealed class VehicleDefinition
{
    public string id;               // "vehicle.*"
    public string displayName;
    public string visualKey;        // kunci untuk Unity layer, bukan path asset
    public SlotDefinition[] slots;
}
```

### 4.4 PartDefinition

```csharp
[Serializable]
public sealed class PartDefinition
{
    public string id;                  // "part.<kategori>.*"
    public string displayName;
    public PartCategory category;
    public string[] fitmentKeys;       // minimal 1; slot cocok bila fitmentKey slot ada di sini
    public string[] requiredToolIds;   // boleh kosong; berlaku untuk pasang DAN lepas
    public float installSeconds;       // durasi kerja (dipakai Unity layer, bukan oleh VehicleAssembly)
    public float removeSeconds;
    public float massKg;
    public int baseValue;              // nilai dasar (mata uang abstrak)
    public string visualKey;
}
```

### 4.5 ToolDefinition

```csharp
[Serializable]
public sealed class ToolDefinition
{
    public string id;           // "tool.*"
    public string displayName;
    public string visualKey;
}
```

### 4.6 Fault (DRAFT — belum dipakai logika apa pun di Fase 2)

```csharp
[Serializable]
public sealed class FaultTrigger
{
    public PartCategory category;    // fault aktif bila ada part terpasang kategori ini
    public float conditionBelow;     // dan condition-nya di bawah nilai ini (0..1)
}

[Serializable]
public sealed class FaultDefinition
{
    public string id;                // "fault.*"
    public string displayName;
    public string[] symptomKeys;     // kunci gejala untuk UI/diagnostik
    public FaultTrigger[] triggers;
}

[Serializable]
public sealed class FaultState
{
    public string faultDefinitionId;
    public string vehicleId;
    public bool discovered;
}
```

Status draft: bentuk ini dapat berubah saat modul Diagnostics dirancang. Perubahan tidak dianggap breaking selama belum ada save yang memuatnya.

### 4.7 State runtime

```csharp
[Serializable]
public sealed class PartInstance
{
    public string partId;            // GUID "N" (§2.2)
    public string definitionId;      // "part.*"
    public float condition;          // 0..1 (1 = baru)
    public float dirt;               // 0..1 (0 = bersih)
}

[Serializable]
public sealed class SlotState
{
    public string slotId;
    public PartInstance part;        // null = slot kosong
}

[Serializable]
public sealed class VehicleState
{
    public string vehicleId;         // GUID "N"
    public string definitionId;      // "vehicle.*"
    public float odometerKm;
    public List<SlotState> slots;    // satu entri per slot di definisi (urutan bebas)
}

[Serializable]
public sealed class InventoryState
{
    public List<PartInstance> parts; // part lepas yang dimiliki pemain
    // Stack consumable (oli, filter, dll.) ditunda; tambah di versi skema berikutnya.
}
```

Catatan:
- `VehicleState.slots` harus memuat **tepat satu `SlotState` per slot definisi** (I-1).
- Penyimpanan berupa daftar (bukan dictionary) agar JSON sederhana; `VehicleAssembly` membangun indeks `slotId → SlotState` di memori.
- `partId` pada `InventoryState.parts` unik dan **tidak boleh** muncul juga di kendaraan mana pun (I-4, §6.8).

### 4.8 DefinitionCatalog

```csharp
public interface IDefinitionCatalog
{
    bool TryGetVehicle(string id, out VehicleDefinition definition);
    bool TryGetPart(string id, out PartDefinition definition);
    bool TryGetTool(string id, out ToolDefinition definition);
    bool TryGetFault(string id, out FaultDefinition definition);

    // Enumerasi hanya-baca untuk validator (urutan ID ascending agar deterministik).
    IReadOnlyList<VehicleDefinition> Vehicles { get; }
    IReadOnlyList<PartDefinition> Parts { get; }
    IReadOnlyList<ToolDefinition> Tools { get; }
    IReadOnlyList<FaultDefinition> Faults { get; }
}

public sealed class DefinitionCatalog : IDefinitionCatalog
{
    // Diisi oleh ContentLoader (Unity layer) saat Bootstrap; read-only setelahnya.
    public void AddVehicle(VehicleDefinition d);   // ID duplikat -> InvalidOperationException
    public void AddPart(PartDefinition d);
    public void AddTool(ToolDefinition d);
    public void AddFault(FaultDefinition d);
}
```

### 4.9 SaveData

```csharp
[Serializable]
public sealed class SaveData
{
    public int schemaVersion;           // saat ini = 1
    public string savedAtUtc;           // ISO-8601 UTC
    public long saveCounter;            // naik 1 pada setiap save sukses; memilih berkas terbaru saat recovery (§7.3)
    public List<VehicleState> vehicles;
    public InventoryState inventory;
    // Ekonomi, pelanggan, upgrade: ditambahkan dengan menaikkan schemaVersion + migrasi.
}
```

---

## 5. Format File Konten (definisi)

- Lokasi: `Assets/_Project/Resources/Definitions/<jenis>/<id>.json`, jenis ∈ `vehicles | parts | tools | faults`.
- **Satu definisi per file.** Nama file = `<id>.json`.
- Encoding UTF-8 (tanpa BOM), indentasi 2 spasi.
- Amplop:

```json
{
  "kind": "vehicle",
  "schema": 1,
  "definition": { }
}
```

- `kind` ∈ `vehicle | part | tool | fault`. `schema` = versi format konten jenis itu (saat ini 1).
- `definition` = objek dengan field persis seperti §4 (camelCase).
- Loader menolak: `kind` tidak cocok dengan folder, `id` tidak cocok nama file, ID tidak valid/duplikat, `schema` lebih baru dari yang didukung.

### Contoh — kendaraan

`vehicles/vehicle.sedan_basic.json`
```json
{
  "kind": "vehicle",
  "schema": 1,
  "definition": {
    "id": "vehicle.sedan_basic",
    "displayName": "Sedan Basic",
    "visualKey": "vehicles/sedan_basic",
    "slots": [
      {
        "slotId": "body.hood",
        "displayName": "Kap Mesin",
        "parentSlotId": null,
        "acceptedCategory": "Body",
        "fitmentKey": "fit.sedan_basic.hood",
        "accessBlockedBySlotIds": [],
        "defaultPartDefinitionId": "part.body.hood_basic"
      },
      {
        "slotId": "body.front_bumper",
        "displayName": "Bumper Depan",
        "parentSlotId": null,
        "acceptedCategory": "Body",
        "fitmentKey": "fit.sedan_basic.front_bumper",
        "accessBlockedBySlotIds": [],
        "defaultPartDefinitionId": "part.body.front_bumper_basic"
      },
      {
        "slotId": "engine_bay.radiator",
        "displayName": "Radiator",
        "parentSlotId": null,
        "acceptedCategory": "Cooling",
        "fitmentKey": "fit.sedan_basic.radiator",
        "accessBlockedBySlotIds": ["body.front_bumper"],
        "defaultPartDefinitionId": "part.cooling.radiator_basic"
      },
      {
        "slotId": "engine_bay.engine",
        "displayName": "Mesin",
        "parentSlotId": null,
        "acceptedCategory": "Engine",
        "fitmentKey": "fit.sedan_basic.engine",
        "accessBlockedBySlotIds": ["body.hood"],
        "defaultPartDefinitionId": "part.engine.i4_1500"
      },
      {
        "slotId": "engine_bay.spark_plug_1",
        "displayName": "Busi 1",
        "parentSlotId": "engine_bay.engine",
        "acceptedCategory": "Electrical",
        "fitmentKey": "fit.spark_plug_14mm",
        "accessBlockedBySlotIds": ["body.hood"],
        "defaultPartDefinitionId": "part.electrical.spark_plug_std"
      }
    ]
  }
}
```

### Contoh — part

`parts/part.electrical.spark_plug_std.json`
```json
{
  "kind": "part",
  "schema": 1,
  "definition": {
    "id": "part.electrical.spark_plug_std",
    "displayName": "Busi Standar",
    "category": "Electrical",
    "fitmentKeys": ["fit.spark_plug_14mm"],
    "requiredToolIds": ["tool.wrench_set"],
    "installSeconds": 8,
    "removeSeconds": 6,
    "massKg": 0.1,
    "baseValue": 15,
    "visualKey": "parts/spark_plug_std"
  }
}
```

---

## 6. Kontrak Vehicle (`UML.Vehicle`)

### 6.1 API perakitan

```csharp
namespace UML.Vehicle
{
    public enum AssemblyError
    {
        None,
        UnknownSlot,
        InvalidPartInstance,
        UnknownPartDefinition,
        SlotOccupied,
        SlotEmpty,
        PartAlreadyMounted,
        PartNotInTransit,
        CategoryMismatch,
        FitmentMismatch,
        ParentNotMounted,
        ChildrenNotEmpty,
        AccessBlocked,
        MissingTool
    }

    public readonly struct AssemblyResult
    {
        public bool Success { get; }
        public AssemblyError Error { get; }
        public string SlotId { get; }
        // Id terkait kegagalan: slot penghalang (AccessBlocked/ChildrenNotEmpty/ParentNotMounted)
        // atau tool yang kurang (MissingTool). Null/kosong bila tidak relevan.
        public IReadOnlyList<string> Related { get; }

        public static AssemblyResult Ok(string slotId);
        public static AssemblyResult Fail(AssemblyError error, string slotId, IReadOnlyList<string> related = null);
    }

    public interface IVehicleAssembly
    {
        VehicleState State { get; }
        VehicleDefinition Definition { get; }

        PartInstance GetPart(string slotId);   // null bila slot kosong; UnknownSlot -> ArgumentException

        AssemblyResult CanInstall(string slotId, PartInstance part, IReadOnlyCollection<string> availableToolIds);
        AssemblyResult CanRemove(string slotId, IReadOnlyCollection<string> availableToolIds);

        AssemblyResult Install(string slotId, PartInstance part, IReadOnlyCollection<string> availableToolIds);
        AssemblyResult Remove(string slotId, IReadOnlyCollection<string> availableToolIds, out PartInstance removed);
    }

    public sealed class VehicleAssembly : IVehicleAssembly
    {
        // Satu-satunya dependensi kepemilikan adalah IPartCustody (§6.8.1): antarmuka sempit
        // yang TIDAK mengenal InventoryState, PartTransferService, maupun modul Inventory.
        public VehicleAssembly(VehicleState state, VehicleDefinition definition,
                               IDefinitionCatalog catalog, IPartCustody custody, IEventBus events);
        // Constructor: ArgumentException bila state.definitionId != definition.id.
    }
}
```

Perilaku:
- **V-1 Atomik (urutan dan jaminan).** `Install`/`Remove` memvalidasi ulang seluruh aturan (tidak percaya hasil `Can*` sebelumnya). Urutan langkah **tetap**: (1) validasi penuh **tanpa mutasi**; (2) pembaruan kepemilikan lewat `IPartCustody` (`CommitInstalled`/`CommitRemoved`); (3) penugasan `slot.part` (satu-satunya mutasi `VehicleState`, penugasan sederhana yang tidak dapat gagal); (4) publish event ke `IEventBus` yang diberikan (ditahan bila bus itu sedang buffering di dalam transaksi, §6.8.4). Langkah yang dapat melempar ditempatkan **sebelum** langkah yang tidak dapat gagal. Jaminan: (a) gagal atau melempar di langkah 1–2 → `VehicleState` dan custody **tidak berubah** (custody atomik, LD-8); (b) bila langkah 3 gagal secara luar biasa setelah langkah 2, `VehicleAssembly` **membalik langkah 2** (custody dikembalikan) lalu melempar ulang; bila pembalikan itu juga gagal → `InvalidOperationException` yang oleh pemanggil transaksional diperlakukan sebagai `IntegrityFault`; (c) exception dari langkah 4 (mis. kehabisan memori saat menahan event) terjadi **setelah** mutasi lengkap: kendaraan sudah berubah dan exception dilempar ke pemanggil. Pemanggil transaksional (`PartTransferService`) menangani kasus (c) lewat rollback berbasis observasi (§6.8.4); pemanggil non-transaksional wajib menganggap state sudah berubah.
- **V-2 Kepemilikan objek.** `Install` menyimpan referensi `PartInstance` yang diberikan; `Remove` mengembalikan **instance yang sama**. Pemilik boleh mengubah `condition`/`dirt` instance tersebut (tetap dalam [0, 1]).
- **V-3 Argumen null.** `part == null` → `ArgumentNullException`. `availableToolIds` null → diperlakukan sebagai kumpulan kosong.
- **V-4 Durasi.** `installSeconds/removeSeconds` **tidak** diproses `VehicleAssembly`; operasi bersifat instan setelah Unity layer selesai menjalankan progres kerja.
- **V-5 Guard re-entrancy.** Memanggil `Install`/`Remove` pada kendaraan yang sama dari dalam handler event miliknya → `InvalidOperationException`.
- **V-6 Output `removed`.** `null` bila `Remove` gagal.
- **V-7 Tidak bergantung pada inventaris.** `VehicleAssembly` hanya memutasi `VehicleState` miliknya dan memanggil `IPartCustody` (`CommitInstalled`/`CommitRemoved`). Ia tidak mereferensikan `InventoryState`, `PartTransferService`, atau modul Inventory mana pun. Perpindahan dari/ke `InventoryState` adalah tugas `PartTransferService` (§6.8, ARCHITECTURE §7.3).
- **V-8 Kepemilikan.** `Install` mensyaratkan lokasi part di custody = `InTransit` (OWN-1); `Remove` yang sukses menyetel lokasi part menjadi `InTransit`. `Install` yang dipanggil langsung tanpa transaksi ditolak (`PartNotInTransit`/`PartAlreadyMounted`).
- **V-9 `CanInstall` adalah petunjuk.** `CanInstall` **melewati** langkah kepemilikan (langkah 5 di §6.2) agar UI dapat menanyakan kecocokan part yang masih di inventaris; hanya `Install` yang menegakkan kepemilikan. `CanInstall` tetap menjalankan langkah 2 (`InvalidPartInstance`).
- **V-10 Ketidakkonsistenan internal.** Bila custody/ledger tidak sesuai dengan `VehicleState` saat `Install`/`Remove` (mis. slot terisi tetapi ledger tidak mencatat `VehicleSlot` yang sama), itu kesalahan pemrograman atau korupsi state → `InvalidOperationException`, bukan `AssemblyResult`. Kondisi ini tidak dapat dipicu pemain bila state lolos `SaveDataValidator` (§6.9).
- **V-11 Primitif pembalikan internal.** `VehicleAssembly` juga mengimplementasikan `IAssemblyRevert` (§6.8.4), antarmuka **internal** yang hanya dipakai `PartTransferService` untuk rollback. Primitif ini tanpa aturan pasang/lepas, tanpa alat, dan **tanpa event**.

### 6.2 Aturan memasang part (`Install` / `CanInstall`)

Dievaluasi **berurutan**; kegagalan pertama dikembalikan.

| # | Pemeriksaan | Error |
|---|---|---|
| 1 | `slotId` ada di definisi kendaraan | `UnknownSlot` |
| 2 | **Instance valid:** `part.partId` memenuhi `IdRules.IsValidInstanceId`; `part.definitionId` tidak null dan memenuhi `IdRules.IsValidDefinitionId`; `condition` dan `dirt` bukan NaN/Infinity dan berada di [0, 1] | `InvalidPartInstance` |
| 3 | `part.definitionId` ada di catalog | `UnknownPartDefinition` |
| 4 | Slot kosong | `SlotOccupied` |
| 5 | **Kepemilikan** (hanya dievaluasi oleh `Install`, bukan `CanInstall`): lokasi `part.partId` di custody harus `InTransit` | `PartAlreadyMounted` bila lokasi = `VehicleSlot` (kendaraan mana pun, termasuk ini); `PartNotInTransit` untuk lokasi lain (`Inventory`) atau tidak terdaftar |
| 6 | `partDef.category == slotDef.acceptedCategory` | `CategoryMismatch` |
| 7 | `partDef.fitmentKeys` memuat `slotDef.fitmentKey` | `FitmentMismatch` |
| 8 | Jika `parentSlotId != null`, slot induk terisi | `ParentNotMounted` (Related = induk) |
| 9 | Semua `accessBlockedBySlotIds` kosong | `AccessBlocked` (Related = penghalang yang terisi) |
| 10 | Semua `partDef.requiredToolIds` ada di `availableToolIds` | `MissingTool` (Related = tool yang kurang) |

Sukses → `slot.part = part`, custody: `InTransit` → `VehicleSlot(vehicleId, slotId)`, lalu publish `PartInstalled`.

Jaminan kepemilikan (satu `partId`, satu tempat):
- **OWN-1** Part hanya dapat dipasang bila custody mencatatnya `InTransit`. Itu mencakup: sedang dimiliki kendaraan lain atau kendaraan ini (`PartAlreadyMounted`), masih di inventaris, atau tidak terdaftar (`PartNotInTransit`).
- **OWN-2** Custody hanya mencatat `InTransit` di dalam satu transaksi sinkron (§6.8.6), sehingga pemanggil di luar transaksi tidak dapat menyuplai part `InTransit`.
- **OWN-3** Status kepemilikan melekat pada `partId`, bukan identitas objek. Salinan/klon `PartInstance` dengan `partId` yang sama tidak lolos langkah 5 kecuali aslinya sedang `InTransit` di dalam transaksi yang sama.
- **OWN-4** `partId` dengan format tidak valid ditolak di langkah 2 sebelum custody diperiksa.
- **OWN-5** Satu-satunya kode yang membuat lokasi `InTransit` dari `Inventory` adalah `PartTransferService`; `VehicleAssembly` membuatnya hanya dari `VehicleSlot` pada `Remove`.

Kondisi part (`condition`) **tidak** memengaruhi boleh/tidaknya dipasang selama berada dalam rentang valid (part rusak tetap bisa dipasang; dampaknya urusan diagnostik).

### 6.3 Aturan melepas part (`Remove` / `CanRemove`)

| # | Pemeriksaan | Error |
|---|---|---|
| 1 | `slotId` ada di definisi kendaraan | `UnknownSlot` |
| 2 | Slot terisi | `SlotEmpty` |
| 3 | `part.definitionId` ada di catalog (diperlukan untuk daftar tool) | `UnknownPartDefinition` |
| 4 | Semua slot anak langsung kosong | `ChildrenNotEmpty` (Related = anak yang terisi) |
| 5 | Semua `accessBlockedBySlotIds` kosong | `AccessBlocked` (Related = penghalang yang terisi) |
| 6 | Semua `requiredToolIds` tersedia | `MissingTool` (Related = tool yang kurang) |

Sukses → `slot.part = null`, `removed = part`, custody: `VehicleSlot` → `InTransit`, lalu publish `PartRemoved`. Part tetap berstatus `InTransit` sampai pemanggil (`PartTransferService`, §6.8) menempatkannya.

Cukup memeriksa **anak langsung**: karena I-3, slot cucu hanya bisa terisi bila anaknya terisi. Format `partId` pada part terpasang tidak diperiksa ulang di sini; itu tanggung jawab `SaveDataValidator` saat load dan langkah 2 saat `Install`.

### 6.4 Validasi definisi dan ketercapaian (`VehicleDefinitionValidator`)

```csharp
public static class VehicleDefinitionValidator
{
    // Dipanggil setelah SELURUH konten dimuat ke catalog.
    public static List<ValidationIssue> Validate(VehicleDefinition def, IDefinitionCatalog catalog);
}
```

Dijalankan loader untuk setiap kendaraan saat Bootstrap. Ada `Error` → kendaraan tidak boleh dipakai. Validasi berjalan dalam tiga tahap; tahap C hanya dijalankan bila tahap A dan B tidak menghasilkan `Error`.

**Tahap A — struktur.**

| Kode | Severity | Aturan |
|---|---|---|
| `def.id.invalid` | Error | ID kendaraan/slot tidak sesuai §2.1 |
| `def.id.duplicate` | Error | ID duplikat dalam satu jenis (di catalog) |
| `def.slot.duplicate` | Error | `slotId` kembar dalam satu kendaraan |
| `def.slot.parent_missing` | Error | `parentSlotId` tidak ada, atau menunjuk dirinya sendiri |
| `def.slot.parent_cycle` | Error | Hubungan induk membentuk siklus (harus berupa hutan/pohon) |
| `def.slot.blocker_missing` | Error | `accessBlockedBySlotIds` memuat slot tidak ada atau dirinya sendiri |
| `def.slot.blocker_duplicate` | Warning | Entri ganda pada `accessBlockedBySlotIds` |
| `def.slot.blocker_is_ancestor` | Error | Penghalang adalah induk/leluhur slot itu sendiri. Selalu mustahil: memasang slot mensyaratkan induknya terisi (I-3), sedangkan penghalang mensyaratkan leluhur itu kosong |
| `def.slot.removal_cycle` | Error | Graf prasyarat pelepasan tidak acyclic (lihat di bawah); `Message` memuat jalur siklus |
| `def.slot.default_part_invalid` | Error | `defaultPartDefinitionId` tidak ada, kategori/fitment tidak cocok, atau slot induknya tidak punya default part |
| `def.slot.no_fitment` | Warning | `fitmentKey` kosong |

**Graf prasyarat pelepasan (konvensi arah).** Simpul = slot. Sisi **`Y → X` berarti "`Y` harus kosong sebelum `X` dapat dilepas"**: `Y` adalah prasyarat `X`, dan panah menunjuk ke slot yang diproses *kemudian*. Untuk setiap slot `X` dibuat sisi: (a) `C → X` untuk tiap **anak langsung** `C` dari `X`; (b) `B → X` untuk tiap `B ∈ X.accessBlockedBySlotIds`. Graf ini harus **acyclic**. Contoh: bumper menghalangi radiator → sisi `body.front_bumper → engine_bay.radiator` (bumper dilepas lebih dulu). Pemeriksaan siklus tidak bergantung pada arah; arah menentukan urutan bongkar/rakit di bawah.

*Algoritma dan arah.* Dengan konvensi `Y → X` di atas, **urutan topologis standar (Kahn)** menempatkan `Y` sebelum `X`, sehingga keluarannya langsung **urutan bongkar** (tanpa membalik graf). Langkah: (1) hitung in-degree tiap slot = jumlah prasyaratnya; (2) himpunan siap = slot ber-in-degree 0; (3) ambil slot siap dengan `slotId` terkecil menurut perbandingan ordinal, keluarkan, kurangi in-degree penerusnya; (4) ulangi. Jika tidak semua slot keluar → ada siklus (`TryComputeOrder` mengembalikan `false`). `assemblyOrder` = **kebalikan** `disassemblyOrder`.

*Jaminan struktural.* Jika graf acyclic, urutan bongkar ada dan valid: saat slot `X` dilepas, semua prasyaratnya (anak dan penghalang) sudah dikeluarkan lebih dulu, yaitu kosong (§6.3 langkah 4–5). Urutan rakit (kebalikannya) juga valid: saat slot `X` dipasang, induknya sudah terpasang (sisi `X → induk` membuat induk muncul **setelah** `X` di urutan bongkar, jadi **sebelum** `X` di urutan rakit) dan semua penghalangnya belum terpasang, yaitu kosong (sisi `penghalang → X` membuat penghalang dilepas lebih dulu, jadi dipasang **setelah** `X`). Jadi aturan struktural (§6.2 langkah 8–9) selalu dapat dipenuhi.

**Tahap B — konten terhadap catalog.**

| Kode | Severity | Aturan |
|---|---|---|
| `def.slot.no_compatible_part` | Error | Tidak ada `PartDefinition` di catalog dengan `category == acceptedCategory` dan `fitmentKeys ∋ fitmentKey` (slot tak mungkin diisi) |
| `def.part.tool_missing` | Error | Part yang kompatibel dengan suatu slot (termasuk default part) mensyaratkan `toolId` yang tidak ada di catalog |
| `def.part.fitment_empty` | Warning | Part dengan `fitmentKeys` kosong (tak pernah dapat dipasang) |

**Tahap C — simulasi ketercapaian.** Menjamin aturan validator dan aturan runtime tidak berselisih, karena memakai kelas yang sama:

1. Hitung `disassemblyOrder` dan `assemblyOrder` dengan `TryComputeOrder` (Kahn standar atas sisi `Y → X`; urutan rakit = kebalikan urutan bongkar).
2. Buat `VehicleState` kosong, `PartLedger` sementara, dan bus event sementara (tidak memakai ledger/bus sungguhan).
3. Untuk tiap slot menurut urutan rakit: pilih part (default part bila ada; bila tidak, `PartDefinition` kompatibel pertama berdasarkan urutan ID), buat instance sementara, tandai `InTransit` pada ledger sementara (operasi internal khusus simulasi), lalu panggil `VehicleAssembly.Install` **yang sama dengan runtime**, dengan `availableToolIds` = semua tool di catalog. Harus sukses.
4. Setelah semua slot terisi, bongkar menurut urutan bongkar dengan `Remove`. Semua harus sukses dan kendaraan berakhir kosong.

| Kode | Severity | Aturan |
|---|---|---|
| `def.sim.assemble_failed` | Error | Simulasi rakit-penuh gagal; `Path` = slot pertama yang gagal, `Message` memuat `AssemblyError` |
| `def.sim.disassemble_failed` | Error | Simulasi bongkar-penuh gagal; isi sama |

Batasan: simulasi memakai semua alat, sehingga hanya membuktikan ketercapaian **struktural dan konten**. Apakah pemain punya alat atau part yang dibutuhkan adalah urusan progres/ekonomi, bukan validator. Biaya waktu simulasi masuk anggaran H-9 (ARCHITECTURE §11).

**Urutan deterministik dan validasi seluruh catalog.**

```csharp
public static class VehicleDefinitionValidator
{
    // Kahn standar atas sisi Y -> X ("Y dilepas lebih dulu"); tie-break slotId terkecil (ordinal).
    // disassemblyOrder = urutan bongkar; assemblyOrder = kebalikannya.
    // false bila graf siklik (tahap A gagal); kedua urutan null.
    public static bool TryComputeOrder(VehicleDefinition def,
                                       out string[] disassemblyOrder,
                                       out string[] assemblyOrder);
}

public sealed class CatalogValidationReport
{
    public List<ValidationIssue> Issues;
    public IReadOnlyCollection<string> UsableVehicleIds;     // tanpa Error
    public IReadOnlyCollection<string> RejectedVehicleIds;   // minimal satu Error
    public bool HasErrors { get; }
}

public static class DefinitionCatalogValidator
{
    // Menjalankan VehicleDefinitionValidator untuk SEMUA kendaraan di catalog,
    // ditambah pemeriksaan tingkat-catalog (ID jenis lain, referensi tool).
    public static CatalogValidationReport ValidateAll(IDefinitionCatalog catalog);
}
```

- **Konvensi dan hasil:** sisi `Y → X` = `Y` dilepas lebih dulu; `disassemblyOrder` = keluaran Kahn standar dengan tie-break `slotId` terkecil (ordinal); `assemblyOrder` = kebalikannya. Hasil identik pada setiap pemanggilan dan perangkat. Arah dan urutan dibuktikan oleh kasus uji **urutan aktual**, bukan hanya ada/tidaknya siklus: TC-D20, TC-D30…TC-D41 (§10).
- **Contoh `vehicle.sedan_basic` (§5):** `disassemblyOrder` = [`body.front_bumper`, `body.hood`, `engine_bay.radiator`, `engine_bay.spark_plug_1`, `engine_bay.engine`]; `assemblyOrder` = [`engine_bay.engine`, `engine_bay.spark_plug_1`, `engine_bay.radiator`, `body.hood`, `body.front_bumper`].
- **Penelusuran contoh:** sisi = `body.front_bumper → engine_bay.radiator`, `engine_bay.spark_plug_1 → engine_bay.engine` (anak), `body.hood → engine_bay.engine`, `body.hood → engine_bay.spark_plug_1`. In-degree awal: `body.hood` 0, `body.front_bumper` 0, `engine_bay.radiator` 1, `engine_bay.spark_plug_1` 1, `engine_bay.engine` 2. Siap = {`body.front_bumper`, `body.hood`} → keluar `body.front_bumper` (`f` < `h`); siap = {`body.hood`, `engine_bay.radiator`} → `body.hood`; siap = {`engine_bay.radiator`, `engine_bay.spark_plug_1`} → `engine_bay.radiator`; lalu `engine_bay.spark_plug_1`; terakhir `engine_bay.engine`.
- **Seluruh definisi diperiksa:** `ValidateAll` dijalankan satu kali setelah semua konten dimuat. Kendaraan yang punya `Error` masuk `RejectedVehicleIds` dan **tidak boleh** dipakai (tidak dapat dibuat, tidak dapat dimuat dari save); kendaraan lain tetap dapat dipakai. Save yang merujuk kendaraan yang ditolak diperlakukan seperti ID tidak dikenal (`state.definition_missing`, §7.4).
- Hasil `ValidateAll` diperiksa juga oleh suite kasus uji (§10, TC-D*), sehingga setiap definisi konten baru yang tak dapat dirakit/dibongkar terdeteksi sebelum dipakai.

### 6.5 Invarian state dan validasi (`VehicleStateValidator`)

```csharp
public static class VehicleStateValidator
{
    public static List<ValidationIssue> Validate(VehicleState state, VehicleDefinition def, IDefinitionCatalog catalog);
}
```

Invarian yang harus selalu benar:

- **I-1** `state.slots` memuat tepat satu `SlotState` untuk setiap `slotId` di definisi; tidak ada slot asing.
- **I-2** Struktur slot pada definisi adalah pohon tanpa siklus (dijamin §6.4).
- **I-3** Slot terisi ⇒ slot induknya terisi (jika ada).
- **I-4** Setiap `partId` unik di seluruh save (semua kendaraan + inventaris, termasuk dalam `InventoryState.parts` itu sendiri) dan tercatat di tepat satu lokasi — ditegakkan saat load oleh `SaveDataValidator` (§6.9, memakai `PartLedger.Build`) dan saat runtime oleh ledger hidup (OWN-1…OWN-5).
- **I-5** Untuk setiap part terpasang: `category == acceptedCategory` dan `fitmentKey` slot ∈ `fitmentKeys` part.
- **I-6** `condition` dan `dirt` ∈ [0, 1] (nilai di luar rentang di-*clamp* saat load dengan Warning).
- **I-7** Penghalang akses (`accessBlockedBySlotIds`) membatasi **operasi**, bukan state: slot penghalang dan slot terhalang boleh sama-sama terisi.
- **I-8** Setiap `vehicleId` unik di seluruh save — ditegakkan oleh `SaveDataValidator` (§6.9).
- **I-9** `vehicleId` dan `partId` berformat GUID "N" huruf kecil (§2.2) — kendaraan dan part terpasang diperiksa `VehicleStateValidator`; part di inventaris diperiksa `SaveDataValidator`; part yang dipasang diperiksa lagi saat `Install` (§6.2 langkah 2).

**Pemetaan invarian → penegak.** Aturan `Install`/`Remove` dan validator load harus menegakkan invarian yang sama; tabel ini adalah acuan konsistensi (diuji lewat §10).

| Invarian | `Install` | `Remove` | Saat load | Sumber lain |
|---|---|---|---|---|
| I-1 satu `SlotState` per slot | Slot dicek ada (langkah 1) | Idem (langkah 1) | `VehicleStateValidator`: `state.slot_unknown`/`state.slot_missing` | `VehicleFactory` membangun lengkap |
| I-2 pohon tanpa siklus | — | — | Tahap A definisi (§6.4) | — |
| I-3 terisi ⇒ induk terisi | Langkah 8 | Langkah 4 (anak harus kosong) | `state.parent_not_mounted` | — |
| I-4 satu `partId`, satu lokasi | Langkah 5 (OWN-1) | `Remove` → `InTransit` | `SaveDataValidator` → `PartLedger.Build` | `PartTransferService` |
| I-5 kategori + fitment | Langkah 6–7 | — | `state.part_category_mismatch`/`state.part_fitment_mismatch` | — |
| I-6 `condition`/`dirt` ∈ [0,1] | Langkah 2 menolak di luar rentang/NaN | — | `SaveDataNormalizer` clamp + Warning; NaN → Error `state.value_invalid` | — |
| I-7 penghalang hanya membatasi operasi | Langkah 9 | Langkah 5 | Tidak diperiksa (bukan invarian state) | — |
| I-8 `vehicleId` unik | — | — | `SaveDataValidator` | `IdRules.NewInstanceId` |
| I-9 format ID | Langkah 2 | — | `state.id.invalid` | — |

**`VehicleStateValidator` vs `SaveDataValidator`** (tidak ada pemeriksaan yang dilakukan dua kali):

| | `VehicleStateValidator` | `SaveDataValidator` (§6.9) |
|---|---|---|
| Cakupan | **Satu** `VehicleState` terhadap `VehicleDefinition`-nya | **Seluruh** `SaveData`: semua kendaraan + inventaris + metadata |
| Memeriksa | I-1, I-3, I-5, I-6 (laporan), I-9 untuk ID kendaraan dan part terpasang; keberadaan definisi part | Struktur save, `schemaVersion`, `saveCounter`; I-8 (unik `vehicleId`); I-4 (unik `partId` lintas semua); I-9 untuk part di inventaris; keberadaan definisi part di inventaris |
| Tidak memeriksa | Keunikan lintas objek | Aturan per-kendaraan (didelegasikan ke `VehicleStateValidator`) |
| Dipanggil oleh | `SaveDataValidator`; tes | `SaveService` (load dan verifikasi `.tmp`), tes |
| Ledger | Tidak membangun | Membangun `PartLedger` (satu-satunya implementasi keunikan `partId`) |

Kode isu state:

| Kode | Severity | Pelanggaran |
|---|---|---|
| `state.id.invalid` | Error | `vehicleId`/`partId` bukan GUID "N" |
| `state.id.duplicate` | Error | `partId`/`vehicleId` kembar (I-4) |
| `state.definition_missing` | Error | `definitionId` kendaraan tidak ada di catalog |
| `state.slot_unknown` | Error | Ada `SlotState` untuk slot yang tidak ada di definisi (I-1) |
| `state.slot_missing` | Error | Slot definisi tidak punya `SlotState` (I-1) |
| `state.part_definition_missing` | Error | `definitionId` part tidak ada di catalog |
| `state.part_category_mismatch` | Error | I-5 |
| `state.part_fitment_mismatch` | Error | I-5 |
| `state.parent_not_mounted` | Error | I-3 |
| `state.value_out_of_range` | Warning | I-6 (nilai di luar [0, 1]; dilaporkan oleh `SaveDataNormalizer`) |
| `state.value_invalid` | Error | I-6: `condition`/`dirt` NaN atau Infinity |

Kebijakan: validator bersifat **hanya-baca** dan tidak memperbaiki apa pun. Satu-satunya perubahan sebelum validasi dilakukan `SaveDataNormalizer` (§6.9), yang selalu melaporkan perubahannya. Error pada save = dilaporkan; data **tidak dihapus** (lihat §7.4).

### 6.6 VehicleFactory

```csharp
public static class VehicleFactory
{
    // Membuat kendaraan "stock": setiap slot diisi defaultPartDefinitionId (jika ada),
    // condition = 1, dirt = 0, vehicleId/partId baru via IdRules.NewInstanceId().
    // Mengisi dari akar ke daun agar I-3 terpenuhi.
    // Setiap default part didaftarkan lewat custody.RegisterNewInSlot(partId, vehicleId, slotId).
    public static VehicleState CreateStock(VehicleDefinition def, IDefinitionCatalog catalog, IPartCustody custody);
}
```

Pemanggil (mis. generator pelanggan, nanti) dapat mengubah `condition/dirt` atau mengosongkan slot setelahnya, asalkan invarian tetap terpenuhi (validasi ulang dengan `VehicleStateValidator`).

### 6.7 Event Vehicle

```csharp
namespace UML.Vehicle
{
    public readonly struct PartInstalled
    {
        public readonly string VehicleId;
        public readonly string SlotId;
        public readonly string PartId;            // instance GUID
        public readonly string PartDefinitionId;
        public PartInstalled(string vehicleId, string slotId, string partId, string partDefinitionId);
    }

    public readonly struct PartRemoved
    {
        public readonly string VehicleId;
        public readonly string SlotId;
        public readonly string PartId;
        public readonly string PartDefinitionId;
        public PartRemoved(string vehicleId, string slotId, string partId, string partDefinitionId);
    }
}
```

Event transaksi inventaris (dipublikasikan oleh `PartTransferService` setelah titik commit transaksi, §6.8.4; hanya memuat `PartId` dan `PartDefinitionId`):

```csharp
public readonly struct PartTakenFromInventory   // part keluar dari inventaris dan sudah terpasang
{
    public readonly string PartId;
    public readonly string PartDefinitionId;
    public PartTakenFromInventory(string partId, string partDefinitionId);
}

public readonly struct PartStoredInInventory    // part hasil lepasan sudah masuk inventaris
{
    public readonly string PartId;
    public readonly string PartDefinitionId;
    public PartStoredInInventory(string partId, string partDefinitionId);
}
```

Event dari modul masa depan (**belum ada**, hanya rencana): `FaultDiscovered` (Diagnostics), `MoneyChanged` (Economy). Masing-masing didefinisikan di modul pemiliknya, mengikuti aturan §3.2.

### 6.8 Kepemilikan part dan transaksi inventaris

#### 6.8.1 Lokasi part, `IPartCustody`, dan `PartLedger`

```csharp
namespace UML.Vehicle
{
    public enum PartLocationKind { VehicleSlot, Inventory, InTransit }

    public readonly struct PartLocation
    {
        public PartLocationKind Kind { get; }
        public string VehicleId { get; }   // hanya untuk VehicleSlot
        public string SlotId { get; }      // hanya untuk VehicleSlot
    }

    // Antarmuka SEMPIT yang dilihat VehicleAssembly dan VehicleFactory.
    // Tidak mengenal InventoryState, PartTransferService, atau modul Inventory.
    public interface IPartCustody
    {
        bool TryGetLocation(string partId, out PartLocation location);

        // InTransit -> VehicleSlot. InvalidOperationException bila lokasi saat ini bukan InTransit.
        void CommitInstalled(string partId, string vehicleId, string slotId);

        // VehicleSlot(vehicleId, slotId) -> InTransit. InvalidOperationException bila lokasi tidak cocok.
        void CommitRemoved(string partId, string vehicleId, string slotId);

        // Untuk part yang baru dibuat langsung di slot (VehicleFactory). partId sudah ada -> InvalidOperationException.
        void RegisterNewInSlot(string partId, string vehicleId, string slotId);
    }

    public interface IPartLedger
    {
        bool TryGetLocation(string partId, out PartLocation location);
        int Count { get; }
        int InTransitCount { get; }
    }

    public sealed class PartLedger : IPartLedger, IPartCustody
    {
        // Membangun indeks dari state. partId ganda -> ValidationIssue Error "state.id.duplicate".
        // Dipanggil SaveDataValidator; pemanggil lain tidak boleh memakai ledger hasil build yang berisi Error.
        public static PartLedger Build(IReadOnlyList<VehicleState> vehicles,
                                       InventoryState inventory,
                                       List<ValidationIssue> issues);

        // Membandingkan ledger hidup dengan state; selisih -> Error "state.ledger_mismatch".
        public void VerifyAgainst(IReadOnlyList<VehicleState> vehicles,
                                  InventoryState inventory,
                                  List<ValidationIssue> issues);

        // Operasi sisi-inventaris bersifat INTERNAL ke UML.Vehicle dan hanya dipakai PartTransferService:
        // MoveInventoryToTransit(partId) dan MoveTransitToInventory(partId); keduanya atomik (LD-8).
        // Tes memakai InternalsVisibleTo.
    }
}
```

Aturan:
- **LD-1** Setiap `PartInstance` (di kendaraan mana pun atau inventaris) tercatat di **tepat satu** lokasi.
- **LD-2** Keunikan `partId` lintas seluruh kendaraan dan inventaris dibangun **sekali** oleh `PartLedger.Build`, dipanggil oleh `SaveDataValidator` (§6.9). Save dengan duplikasi tidak dimuat sebagian; ia dilaporkan sebagai Error (§7.3).
- **LD-3** Ledger **tidak disimpan** ke save; ia diturunkan dari state saat load. Lokasi `InTransit` tidak pernah muncul dari `Build`.
- **LD-4** `InTransitCount` harus 0 di luar transaksi. `SaveService` menolak menyimpan bila tidak 0.
- **LD-5** `VerifyAgainst` dijalankan sebelum save dan, pada build development, **sebelum titik commit** transaksi (§6.8.4); selisih = `IntegrityFault` dan event tertahan dibuang.
- **LD-6** Pembuatan part baru (pabrik, toko, hadiah) wajib mendaftarkannya (`RegisterNewInSlot` atau operasi modul pemiliknya); penghapusan part (jual/buang/hancur) wajib melalui operasi modul pemiliknya yang menghapus dari ledger. Tidak ada jalur lain.
- **LD-7** Dependensi: `VehicleAssembly` dan `VehicleFactory` hanya mengenal `IPartCustody`; hanya `PartTransferService` dan `SaveDataValidator` mengenal `PartLedger` beserta `InventoryState`.
- **LD-8** **Atomisitas custody/ledger.** Setiap metode `IPartCustody` dan setiap operasi internal `PartLedger` memvalidasi **seluruh** prasyarat lebih dulu, baru memutasi. Bila melempar, tidak ada perubahan. Dengan demikian pemanggil boleh mengandalkan "melempar = tidak berubah" dan hanya perlu membalik langkah-langkah sebelumnya miliknya sendiri.

Kode isu ledger: `state.id.duplicate` (Error), `state.ledger_mismatch` (Error).

#### 6.8.2 Pembagian tanggung jawab

| Pekerjaan | `VehicleAssembly` | `PartTransferService` (orkestrator) | Unity layer | `SaveService` |
|---|---|---|---|---|
| Aturan pasang/lepas (§6.2–6.3) | **Ya** | — | — | — |
| Mutasi `VehicleState` | **Ya** (miliknya sendiri) | — | — | — |
| Mutasi `InventoryState` | **Tidak** | **Ya** (satu-satunya) | Tidak | Tidak |
| Kepemilikan lewat `IPartCustody` | `VehicleSlot` ↔ `InTransit` | `Inventory` ↔ `InTransit` | Tidak | Membaca saja |
| Rollback / kompensasi | — | **Ya** | — | — |
| Guard transaksi bersarang | — | **Ya** | — | — |
| Menahan/mengirim/membuang event (commit/rollback) | Hanya `Publish` ke bus yang diberikan | **Ya** (mengendalikan `TransactionalEventBus`) | Hanya berlangganan | — |
| Durasi kerja (progres) | Tidak | Tidak | **Ya** (sebelum transaksi) | — |
| Validasi global save | — | — | — | **Ya** (`SaveDataValidator`) |
| Menolak save saat transaksi/`IntegrityFault` | — | Menyediakan status | — | **Ya** |

Tanggung jawab orkestrator (`PartTransferService`), seluruhnya:
1. Satu-satunya pemilik mutasi `InventoryState` dan transisi `Inventory` ↔ `InTransit`.
2. Menjaga invarian "satu part, satu tempat" sebelum dan sesudah **setiap** panggilan publiknya.
3. Menjalankan rollback **berbasis observasi** (§6.8.4) dengan primitif pembalikan internal bila ada langkah gagal; memverifikasinya terhadap snapshot; menyatakan `IntegrityFault` dan **tidak mengklaim rollback sukses** bila pembalikan atau verifikasi gagal.
4. Menolak transaksi bersarang (`TransactionInProgress`).
5. Mengendalikan `TransactionalEventBus`: menahan event selama transaksi, mengirimkannya (termasuk `PartTakenFromInventory`/`PartStoredInInventory`) hanya setelah titik commit, dan membuangnya saat rollback atau kompensasi.
6. Tidak menjalankan aturan pasang/lepas sendiri; ia selalu mendelegasikannya ke `IVehicleAssembly`.

#### 6.8.3 `PartTransferService`

```csharp
namespace UML.Vehicle
{
    public enum TransferError { None, PartNotInInventory, TransactionInProgress, Rejected, InternalFault }

    public readonly struct TransferResult
    {
        public bool Success { get; }
        public TransferError Error { get; }
        public AssemblyResult Assembly { get; }   // terisi bila Error == Rejected
        public bool EventsIncomplete { get; }     // true bila transaksi COMMITTED tetapi pengiriman event gagal sebagian/seluruhnya (§6.8.4)
    }

    public sealed class PartTransferService
    {
        public PartTransferService(PartLedger ledger, InventoryState inventory,
                                   TransactionalEventBus events, ILog log);

        public TransferResult InstallFromInventory(IVehicleAssembly vehicle, string partId,
                                                   string slotId, IReadOnlyCollection<string> availableToolIds);

        public TransferResult RemoveToInventory(IVehicleAssembly vehicle, string slotId,
                                                IReadOnlyCollection<string> availableToolIds);

        public bool IsTransactionActive { get; }   // true hanya di dalam salah satu metode di atas
        public bool IntegrityFault { get; }        // true bila rollback gagal atau verifikasi pasca-rollback tidak identik; memblokir save (§7.2)
        public long CommitSerial { get; }          // naik 1 pada setiap titik commit; SaveService memakainya (selain event) untuk menandai dirty
    }
}
```

Status modul: `PartLedger` dan `PartTransferService` sementara berada di `UML.Vehicle` karena modul Inventory belum ada; bila modul itu dibuat, keduanya dapat dipindahkan lewat keputusan baru (D-018).

#### 6.8.4 Titik commit, alur transaksi, dan rollback

**Definisi.**
- **Commit lokal** (`VehicleAssembly`): mutasi slot + pembaruan custody selesai pada satu kendaraan (V-1). Ini **bukan** titik commit transaksi; event dari langkah ini hanya ditahan.
- **Titik commit transaksi** (`PartTransferService`): saat **seluruh** mutasi (`VehicleState`, `InventoryState`, ledger) selesai dan invarian terpenuhi: part berada di lokasi akhir (`VehicleSlot` atau `Inventory`) dan `InTransitCount` untuk part itu kembali seperti sebelum transaksi. Pada build development, `PartLedger.VerifyAgainst` dijalankan tepat **sebelum** titik ini. Pada titik commit dua penugasan sederhana dilakukan **lebih dulu**: `committed = true` dan `CommitSerial` bertambah 1 (lihat struktur exception-safety di bawah).
- **Sebelum titik commit:** rollback masih mungkin; semua event ditahan di `TransactionalEventBus`.
- **Setelah titik commit:** rollback state **tidak pernah** dilakukan. Exception apa pun setelahnya, termasuk dari `events.Commit()`, **tidak membatalkan** commit; penanganannya mengikuti struktur exception-safety di bawah. Exception handler terisolasi (E-8, TE-7).
- **Kapan event boleh dipublikasikan:** hanya setelah titik commit. Transaksi yang dibatalkan **tidak mengirim satu event pun**.

**Struktur exception-safety (konseptual: `try/finally` bertingkat).** Setiap metode publik `PartTransferService` mengikuti tiga lapisan agar pembersihan tidak dapat dilewati oleh exception dari flush event:

1. **Guard.** `IsTransactionActive == true` → `Fail(TransactionInProgress)` **sebelum menyentuh apa pun** (flag milik transaksi lain tidak diubah dan tidak direset). Selain itu: `IsTransactionActive = true`.
2. **Lapisan A (terluar, `try/finally`).** `finally` A hanya berisi `IsTransactionActive = false` dan **tidak memanggil apa pun yang dapat melempar**. Karena `Commit` dipanggil di `finally` B (di dalam A), flag tetap `true` selama flush sehingga transaksi bersarang dari handler ditolak (`TransactionInProgress`). Maka flag selalu kembali false, apa pun yang terjadi di lapisan dalam, termasuk bila `events.Commit()`, `events.Rollback()`, atau pencatatan log melempar.
3. **Lapisan B (di dalam A, `try/finally`): siklus event.** Isi `try`: `events.BeginTransaction()` lalu lapisan C. Isi `finally` B: pembersihan event dijalankan **di dalam `try/catch` sendiri** sehingga exception-nya tidak keluar dan tidak melewati lapisan A:
   - bila `committed` dan `events.IsBuffering` → `events.Commit()`;
   - bila belum `committed` dan `events.IsBuffering` → `events.Rollback()`;
   - exception dari pembersihan **ditangkap tanpa pernah dilempar ulang**: **pertama** state ditetapkan (`EventsIncomplete = true` bila `committed`; simpan exception sekunder), **baru kemudian** dicatat lewat `SafeLog` sebagai **sekunder** (LG-3, LG-4). Kegagalan `SafeLog`/`ILog` tidak berdampak (LG-5);
   - setelah itu, bila `events.IsBuffering` masih true (mustahil menurut TE-9) → `IntegrityFault = true` **lebih dulu**, lalu `SafeLog.Error`.
4. **Lapisan C (di dalam B, `try/catch`): state.** Langkah maju (mutasi, verifikasi, titik commit). `catch`: bila `committed == false` → jalankan R-seq (R1–R4) lalu lempar ulang; bila `committed == true` → **tidak ada rollback**, lempar ulang.

Urutan unwinding saat exception: C (rollback state) → `finally` B (siklus event) → `finally` A (reset flag).

**Titik commit tidak dapat terpotong.** Dua penugasan di titik commit (`committed = true`, `CommitSerial++`) adalah penugasan sederhana tanpa pemanggilan metode; keduanya dilakukan **sebelum** pemanggilan apa pun yang dapat melempar (probe `CommitPoint`, flush event). Karena itu setiap exception yang terlihat setelah titik ini dianggap pasca-commit, dan `CommitSerial` tidak pernah tertinggal dari state yang committed.

**Prioritas exception.** Exception asli dari lapisan C (bila ada) selalu yang diteruskan; exception sekunder dari B/A **hanya dicatat** dan tidak pernah menggantikan yang asli. Pencatatan memakai `SafeLog` yang tidak pernah melempar (LG-1), sehingga **exception dari logger tidak dapat menggantikan exception asli** maupun melewati reset flag di lapisan A; blok `catch` di lapisan B dan C hanya berisi penyimpanan, penugasan flag, dan `SafeLog` (LG-4).

**Bila `events.Commit()` gagal di tengah pengiriman (setelah titik commit):**
- State yang sudah committed **tidak di-rollback**: R-seq dan R4 tidak dijalankan karena `committed == true`.
- Per TE-10, `Commit` tetap mencoba semua event; event yang sudah terkirim tetap terkirim, event yang gagal hilang (TE-11, TE-12), dan event berikutnya tetap dicoba.
- Hasil transaksi: **`Ok` dengan `EventsIncomplete = true`** dan pencatatan Error lewat `SafeLog` (hasilnya tidak bergantung pada keberhasilan logging, LG-3). Transaksi **tidak** dilaporkan gagal (state memang sudah berubah, sehingga pelaporan gagal akan menyesatkan dan mengundang percobaan ulang yang keliru). Exception dari flush tidak dilempar ke pemanggil bila tidak ada exception asli.
- `IsTransactionActive` direset oleh lapisan A; `IsBuffering == false` (TE-9); `CommitSerial` sudah bertambah sebelum flush sehingga tidak bergantung pada event.
- Tidak ada percobaan ulang otomatis (TE-11). Komponen yang bergantung pada event (mis. `VehicleView`) harus dapat memulihkan tampilan dari state.


**Primitif pembalikan internal.** Rollback tidak memakai aturan pasang/lepas (yang bergantung pada alat dan memublikasikan event) melainkan primitif khusus:

```csharp
// INTERNAL ke UML.Vehicle; diimplementasikan VehicleAssembly (V-11); hanya dipakai PartTransferService.
internal interface IAssemblyRevert
{
    // Pra: slot berisi `part` (referensi sama) DAN custody mencatat VehicleSlot(vehicleId, slotId).
    // Aksi: custody.CommitRemoved(...) lalu slot.part = null. Tanpa aturan, tanpa alat, tanpa event.
    void RevertInstall(string slotId, PartInstance part);

    // Pra: slot kosong DAN custody mencatat InTransit untuk part.partId.
    // Aksi: custody.CommitInstalled(...) lalu slot.part = part. Tanpa aturan, tanpa alat, tanpa event.
    void RevertRemove(string slotId, PartInstance part);
}
```

- **RV-1** Validasi pra dulu, baru mutasi; pra tidak terpenuhi → `InvalidOperationException` **sebelum** mutasi apa pun (diperlakukan sebagai `IntegrityFault` oleh orkestrator).
- **RV-2** Atomik dengan urutan yang sama seperti V-1 (custody dulu, lalu penugasan slot).
- **RV-3** Tidak memublikasikan event dan tidak mengubah apa pun selain slot target dan custody.
- **RV-4** `PartTransferService` mensyaratkan `vehicle` mengimplementasikan `IAssemblyRevert`; bila tidak → `ArgumentException` **sebelum** mutasi apa pun.

**Snapshot terbatas** dicatat sebelum mutasi pertama (bila pencatatan melempar → belum ada mutasi):
- Pasang: `partId`, referensi `part`, indeks `i` di `inventory.parts`, jumlah inventaris, lokasi ledger part (`Inventory`), `InTransitCount`, isi slot target sebelumnya (`null`).
- Lepas: `partId`, referensi `part` dari slot, `slotId`, jumlah inventaris, lokasi ledger part (`VehicleSlot(vehicleId, slotId)`), `InTransitCount`.

**Prosedur rollback berbasis observasi (R-seq).** Rollback **tidak** memakai penghitung langkah; ia mengamati state nyata dan membalik hanya yang benar-benar terjadi, sehingga benar untuk kegagalan di titik mana pun, termasuk exception di tengah sebuah langkah:

*Pasang (`InstallFromInventory`):*
- **R1** Jika slot berisi `part` (referensi sama) → `RevertInstall(slotId, part)`.
- **R2** Jika ledger mencatat `partId` = `InTransit` → `MoveTransitToInventory(partId)`.
- **R3** Jika `inventory.parts` tidak memuat `part` → `Insert(min(i, Count), part)` (indeks semula valid karena hanya transaksi ini yang mengubah inventaris selama transaksi).
- **R4** Verifikasi snapshot.

*Lepas (`RemoveToInventory`):*
- **R1** Jika `inventory.parts` memuat `part` (referensi sama, dicari dari ujung) → `RemoveAt` elemen itu.
- **R2** Jika ledger mencatat `partId` = `Inventory` → `MoveInventoryToTransit(partId)`.
- **R3** Jika slot target kosong dan ledger mencatat `partId` = `InTransit` → `RevertRemove(slotId, part)`.
- **R4** Verifikasi snapshot.

**R4 — verifikasi identitas dan batas klaim.** Setelah R1–R3, orkestrator membandingkan himpunan terdampak dengan snapshot: isi, urutan, dan jumlah `inventory.parts`; isi slot target; lokasi ledger part; `InTransitCount`. Klaim "rollback sukses" **hanya** diberikan bila semuanya identik. Identitas **seluruh** `VehicleState`/`InventoryState`/`PartLedger` dibuktikan di tes lewat perbandingan mendalam (§10.9); di produksi diandalkan jaminan V-1 bahwa hanya slot target yang berubah, dengan `PartLedger.VerifyAgainst` sebelum save (LD-5) sebagai jaring kedua.

**Kegagalan rollback.** Bila langkah R1–R3 melempar, atau R4 tidak identik, atau `VerifyAgainst` mendeteksi inkonsistensi: `IntegrityFault = true` (ditetapkan **sebelum** pencatatan, LG-3), `SafeLog.Error`, `events.Rollback()`, part dimasukkan ke daftar karantina memori, hasil `InternalFault`, dan **tidak ada klaim rollback sukses**. Save diblokir (§7.2 langkah 1). Exception asli diteruskan; exception sekunder hanya dicatat lewat `SafeLog`.

**`InstallFromInventory(vehicle, partId, slotId, tools)`** — alur maju:
1. Lokasi `partId` di ledger harus `Inventory`; jika tidak → `Fail(PartNotInInventory)`. Tidak ada perubahan.
2. Catat snapshot.
3. `inventory.parts.RemoveAt(i)`; `MoveInventoryToTransit(partId)`.
4. `r = vehicle.Install(slotId, part, tools)` (validasi ulang penuh, atomik; `PartInstalled` **ditahan**).
5. Jika `r.Success`: tahan `PartTakenFromInventory`; (development) `VerifyAgainst`; **titik commit**; `events.Commit()` → `PartInstalled`, `PartTakenFromInventory` terkirim → `Ok`.
6. Jika `r` gagal (aturan): jalankan R-seq; sukses → `Fail(Rejected, r)`. Jika exception di langkah mana pun: jalankan R-seq lalu lempar ulang exception.

**`RemoveToInventory(vehicle, slotId, tools)`** — alur maju:
1. Catat snapshot (slot terisi diperlukan; bila kosong → `Fail(Rejected, SlotEmpty)` tanpa perubahan).
2. `r = vehicle.Remove(slotId, tools, out part)` (`PartRemoved` **ditahan**). Gagal (aturan) → R-seq (tanpa efek) → `Fail(Rejected, r)`.
3. `inventory.parts.Add(part)`; `MoveTransitToInventory(partId)`; tahan `PartStoredInInventory`.
4. (Development) `VerifyAgainst`; **titik commit**; `events.Commit()` → `PartRemoved`, `PartStoredInInventory` terkirim → `Ok`.
5. Exception di langkah 2–4: R-seq (termasuk `RevertRemove`), lalu lempar ulang.

**Titik kegagalan → pembalikan** (acuan untuk tes §10.9):

| Tahap (probe) | Pasang: yang sudah terjadi | Pasang: pembalikan | Lepas: yang sudah terjadi | Lepas: pembalikan |
|---|---|---|---|---|
| `Snapshot` | tidak ada | tidak ada | tidak ada | tidak ada |
| Di dalam `Install`/`Remove`: gagal aturan atau melempar **sebelum** mutasi | inventaris −1, ledger `InTransit` | R2, R3 | tidak ada | (tidak ada yang dibalik) |
| Di dalam `Install`/`Remove`: custody melempar | idem | R2, R3 | tidak ada | (tidak ada yang dibalik) |
| Di dalam `Install`/`Remove`: melempar **setelah** mutasi (publish) | + slot terisi, custody `VehicleSlot` | R1, R2, R3 | slot kosong, custody `InTransit` | R3 |
| `InventoryRemoved` (pasang) | inventaris −1 | R3 | — | — |
| `LedgerInTransit` (pasang) | + ledger `InTransit` | R2, R3 | — | — |
| `VehicleInstalled` / `VehicleRemoved` | + slot terisi | R1, R2, R3 | slot kosong, custody `InTransit` | R3 |
| `InventoryAdded` (lepas) | — | — | + inventaris +1 | R1, R3 |
| `LedgerInInventory` (lepas) | — | — | + ledger `Inventory` | R1, R2, R3 |
| `EventBuffered` | + slot terisi | R1, R2, R3 | + inventaris +1, ledger `Inventory` | R1, R2, R3 |
| `VerifyAgainst` Error atau melempar | idem | R1–R3 best-effort **dan** `IntegrityFault`; tidak ada klaim sukses | idem | R1–R3 best-effort **dan** `IntegrityFault`; tidak ada klaim sukses |
| Setelah `CommitPoint` | committed | **tidak ada rollback**; `finally` B mengirim event (kegagalan flush hanya dilog dan menandai `EventsIncomplete`); exception asli diteruskan | committed | idem |
| Langkah R1–R3 melempar atau R4 tidak identik | — | `IntegrityFault`; tidak ada klaim sukses | — | idem |

#### 6.8.5 Matriks kegagalan

| Skenario | Hasil | State setelahnya | Event terkirim |
|---|---|---|---|
| `Install` ditolak aturan (termasuk `InvalidPartInstance`) | `Rejected`, rollback R-seq | Identik dengan sebelumnya (diverifikasi R4) | Tidak ada |
| Part tidak ada di inventaris (mis. sudah terpasang di kendaraan) | `PartNotInInventory` | Tidak berubah | Tidak ada |
| Transaksi dipanggil saat transaksi lain aktif (termasuk dari handler saat flush) | `TransactionInProgress` | Tidak berubah | Tidak ada |
| Exception tak terduga di tahap mana pun sebelum commit | R-seq lalu exception dilempar ulang | Identik (R4) atau `IntegrityFault` | Tidak ada |
| `Remove` ditolak aturan | `Rejected` | Tidak berubah | Tidak ada |
| Gagal menaruh ke inventaris setelah `Remove` | R-seq (termasuk `RevertRemove`) | Identik dengan sebelumnya (R4) | Tidak ada (buffer dibuang) |
| R1–R3 melempar atau R4 tidak identik | `InternalFault`, `IntegrityFault = true`, save diblokir; **tidak ada klaim rollback sukses** | Memori mungkin tak konsisten; berkas save terakhir tetap aman | Tidak ada |
| `VerifyAgainst` gagal sebelum commit (development) | `InternalFault`, `IntegrityFault = true` (inkonsistensi terdeteksi) walau pembalikan best-effort berhasil | Save diblokir | Tidak ada |
| Handler melempar exception saat flush (termasuk bila `ILog` ikut melempar) | Commit **tidak** dibatalkan (TE-7); `Ok` | Committed; `CommitSerial` sudah bertambah | Event lain tetap terkirim |
| Exception setelah titik commit (mis. probe di `CommitPoint`) | Committed; `finally` B tetap mengirim event; exception asli diteruskan | Committed | Terkirim |
| `events.Commit()` melempar di tengah pengiriman beberapa event | `Ok` dengan `EventsIncomplete = true`; **tanpa rollback** | Committed; `CommitSerial` sudah bertambah; `IsTransactionActive` direset | Yang sudah terkirim tetap terkirim; sisanya tetap dicoba; yang gagal hilang, **tidak pernah dikirim ulang** (TE-10…TE-12) |
| Exception asli di lapisan C **dan** `events.Rollback()`/`Commit()` ikut melempar (bahkan bila `ILog` juga melempar) | Exception asli diteruskan; sekunder dicatat lewat `SafeLog` (tertelan bila logger gagal) | Sesuai R-seq (identik atau `IntegrityFault`); `IsTransactionActive` direset oleh lapisan A | Tidak ada (rollback) |
| `events.IsBuffering` tetap true setelah pembersihan (mustahil menurut TE-9) | `IntegrityFault = true` (sebelum log); `SafeLog.Error` | Tidak diketahui; save diblokir | Tidak ada |
| Proses dimatikan di tengah transaksi | — | Tidak terobservasi di save (§6.8.6); saat dimulai ulang dipakai save valid terakhir | Tidak ada |
| Kode lain memanggil `Install` langsung tanpa transaksi | `PartNotInTransit` atau `PartAlreadyMounted` | Tidak berubah | Tidak ada |

#### 6.8.6 Batas transaksi, event, dan save
- **Definisi:** satu transaksi = **satu pemanggilan** metode publik `PartTransferService`, dari pemeriksaan `IsTransactionActive` sampai `finally`. Tidak boleh membentang melewati pemanggilan metode Unity lain, frame, `await`, atau coroutine.
- **Durasi kerja** (progres pasang/lepas) terjadi **sebelum** transaksi dimulai; transaksi sendiri instan.
- **Pengamat:** karena event ditahan sampai titik commit, handler **tidak pernah** berjalan saat ada part `InTransit` atau saat state setengah jadi. Saat handler berjalan (flush), `InTransitCount == 0` untuk transaksi itu dan state sudah konsisten.
- **Save tidak dapat menyela transaksi:** callback Unity (`Update`, `OnApplicationPause`, dll.) berjalan di main thread dan tidak dapat memotong pemanggilan sinkron yang sedang berjalan. Sebagai pertahanan berlapis, `SaveService` menolak menyimpan bila `InTransitCount != 0`, `IsTransactionActive`, atau `IntegrityFault` (§7.2 langkah 1); berkas tidak disentuh dan state tetap `dirty`.
- **Dirty:** `CommitSerial` adalah **sumber kebenaran** penanda `dirty`. `SaveService` membandingkannya dengan `observedSerial` di titik aman (akhir frame) dan menyetel `dirty = true` bila berbeda. `CommitSerial` naik tepat sekali per transaksi committed, **sebelum** event dikirim, dan tidak pernah naik pada rollback; jadi tetap andal walau pengiriman event gagal, hilang sebagian, atau tidak pernah terjadi. Event commit (`PartInstalled`, `PartRemoved`, `PartTakenFromInventory`, `PartStoredInInventory`) hanya pemicu lebih cepat dan **tidak boleh** menjadi satu-satunya sumber. Rollback tidak menandai `dirty`. Domain tidak mengetahui `SaveService`.
- **Handler event:** handler tidak boleh memulai transaksi atau save (E-10); gunakan `IDeferredQueue`.
- **Antar-kendaraan:** pemindahan langsung antar-kendaraan tidak ada; harus `RemoveToInventory` lalu `InstallFromInventory` (dua transaksi, masing-masing atomik).
- **Pemakaian tanpa transaksi:** `VehicleAssembly` yang dibuat dengan `EventBus` biasa (tes, alat) mem-publish event segera pada commit lokal. Kode produksi harus memakai `TransactionalEventBus` dan `PartTransferService` (TE-8).

#### 6.8.7 Risiko sisa
- Dengan event ditahan, **tidak ada handler yang berjalan di tengah transaksi**, sehingga jalur korupsi "handler memanggil `Install`/`Remove` saat part `InTransit`" tertutup.
- Handler yang memanggil `IVehicleAssembly.Install`/`Remove` langsung **saat flush** (setelah commit) tetap terlarang oleh E-10. Operasinya akan valid terhadap state yang sudah konsisten, tetapi dapat membuat urutan event antar-operasi sulit diprediksi. Transaksi baru dari handler saat flush ditolak (`TransactionInProgress`). Risiko ini dicatat sebagai R-10 (sudah menyempit) di ARCHITECTURE §13.
- Menahan event mengalokasi (TE-6); diterima untuk aksi pemain yang jarang dan perlu diukur.
- Pengiriman event pasca-commit bersifat **at-most-once dan best-effort** (TE-12). Event dapat hilang bila `inner.Publish` gagal, dan tidak pernah dikirim ulang. Dampaknya dibatasi karena state adalah sumber kebenaran dan `CommitSerial` menjaga `dirty`; tetapi komponen yang hanya bergantung pada event (mis. `VehicleView`) dapat tertinggal sampai tampilannya dibangun ulang dari state. Kontrak ini **tidak** menjanjikan exactly-once.
- Verifikasi identitas di produksi dibatasi pada himpunan terdampak (R4); kerusakan di luar himpunan itu yang tidak berasal dari transaksi ini dapat lolos verifikasi runtime. Jaring kedua: `PartLedger.VerifyAgainst` sebelum save (LD-5) dan pembuktian identitas penuh di tes (§10.9).
- Rollback bergantung pada primitif `IAssemblyRevert`; bug pada primitif itu hanya terdeteksi lewat R4 atau tes. Karena itu klaim rollback sukses selalu bersyarat pada R4 lulus.
- Composition yang salah (kode domain mem-publish ke bus `inner`) melewati buffer (TE-8); dicegah oleh aturan composition dan tinjauan kode.

#### 6.8.8 Seam injeksi kegagalan (internal, untuk tes)

Agar kegagalan di setiap tahap dapat diuji tanpa mengubah perilaku produksi, `PartTransferService` dan `VehicleAssembly` menerima *probe* opsional (`null` = nonaktif; biayanya hanya pemeriksaan null):

```csharp
// INTERNAL (InternalsVisibleTo tes). Probe boleh melempar untuk menyimulasikan kegagalan.
internal enum TransferStage
{
    Snapshot, InventoryRemoved, LedgerInTransit, VehicleInstalled, VehicleRemoved,
    InventoryAdded, LedgerInInventory, EventBuffered, Verified, CommitPoint,
    RollbackStep1, RollbackStep2, RollbackStep3, RollbackVerify
}

internal enum AssemblyStage { Validated, CustodyCommitted, SlotMutated, Published }

internal interface ITransactionProbe
{
    void At(TransferStage stage);
    void At(AssemblyStage stage);
}
```

Aturan:
- **PR-1** Probe dipanggil **setelah** langkah bernama selesai (mis. `InventoryRemoved` = tepat sesudah `RemoveAt`), sehingga melempar di situ menyimulasikan kegagalan di antara dua langkah.
- **PR-2** Probe tidak boleh memengaruhi alur selain lewat exception; pengecualian: tes TC-F16 memakai probe di `RollbackStep3` untuk sengaja merusak state agar R4 terdeteksi.
- **PR-3** Fake `IPartCustody` (antarmuka publik) dipakai untuk menyimulasikan kegagalan di dalam custody.
- **PR-4** Probe tidak dipakai di build produksi; keberadaannya bukan bagian dari kontrak publik.

### 6.9 SaveDataValidator dan SaveDataNormalizer

```csharp
namespace UML.Vehicle
{
    // Normalisasi pra-validasi. Satu-satunya langkah yang boleh MENGUBAH SaveData, dan selalu melapor.
    public static class SaveDataNormalizer
    {
        // - koleksi null -> kosong (save.vehicles, inventory, inventory.parts, vehicle.slots)
        // - condition/dirt di luar [0,1] (bukan NaN/Infinity) -> di-clamp, Warning "state.value_out_of_range"
        public static void Normalize(SaveData save, List<ValidationIssue> issues);
    }

    public sealed class SaveValidationResult
    {
        public List<ValidationIssue> Issues;     // semua temuan (tidak fail-fast, kecuali tahap 1)
        public bool IsValid { get; }             // tidak ada Error
        public PartLedger Ledger { get; }        // non-null hanya bila IsValid; dipakai ulang oleh SaveService
    }

    // Satu-satunya gerbang validasi save. Hanya-baca.
    public static class SaveDataValidator
    {
        public static SaveValidationResult Validate(SaveData save, IDefinitionCatalog catalog,
                                                    int supportedSchemaVersion);
    }
}
```

Urutan pemeriksaan `Validate`:
1. **Struktur:** `save`, `vehicles`, `inventory`, `inventory.parts`, dan `slots` tiap kendaraan tidak null → `save.structure_invalid` (Error). Jika gagal, berhenti (tahap lain tak bermakna).
2. **Metadata:** `schemaVersion == supportedSchemaVersion` (setelah migrasi) → `save.schema_unsupported`; `saveCounter >= 0` → `save.counter_invalid`; `savedAtUtc` dapat diparse ISO-8601 → `save.timestamp_invalid` (Warning).
3. **`vehicleId`:** format valid (I-9) dan **unik di seluruh `vehicles`** (I-8) → `state.id.invalid` / `state.id.duplicate`; `Message` menyebut kedua indeks kendaraan yang bentrok.
4. **Per kendaraan:** cari definisi di catalog (`state.definition_missing` bila tidak ada atau ditolak oleh `DefinitionCatalogValidator`), lalu panggil `VehicleStateValidator.Validate` (I-1, I-3, I-5, I-6, I-9 untuk part terpasang).
5. **Inventaris:** tiap `PartInstance`: format `partId` (I-9) → `state.id.invalid`; definisi ada → `state.part_definition_missing`; `condition`/`dirt` NaN/Infinity → `state.value_invalid`.
6. **Kepemilikan:** `PartLedger.Build` atas semua kendaraan dan inventaris; `partId` ganda (antar-slot pada kendaraan yang sama, kendaraan–kendaraan, kendaraan–inventaris, atau dalam inventaris) → **satu** `state.id.duplicate` per `partId` ganda, dengan `Message` yang menyebut **semua** lokasinya (I-4). Tahap ini **satu-satunya** implementasi keunikan `partId`.
7. **Hasil:** `IsValid` bila tidak ada Error; `Ledger` diisi hanya bila valid.

Kode isu tambahan:

| Kode | Severity | Pelanggaran |
|---|---|---|
| `save.structure_invalid` | Error | Objek/koleksi wajib bernilai null |
| `save.schema_unsupported` | Error | `schemaVersion` tidak sama dengan versi yang didukung setelah migrasi |
| `save.counter_invalid` | Error | `saveCounter` negatif |
| `save.timestamp_invalid` | Warning | `savedAtUtc` bukan ISO-8601 |

Aturan:
- **SV-1** `SaveDataValidator` adalah gerbang tunggal: dipakai `SaveService` pada load (§7.3 langkah 2) dan pada verifikasi `.tmp`/`.json` setelah menulis (§7.2 langkah 5 dan 7). Tidak ada jalur memuat save yang melewatinya.
- **SV-2** Save yang tidak valid tidak dimuat sebagian dan tidak diperbaiki otomatis; ia dilaporkan dan diperlakukan sesuai §7.3.
- **SV-3** Validator tidak memeriksa aturan *operasi* (pasang/lepas); itu urusan `VehicleAssembly`. Ia hanya memeriksa invarian *state* (I-1…I-9).

#### 6.9.1 Batas tanggung jawab: `VehicleAssembly` vs `SaveDataValidator`

| | `VehicleAssembly` | `SaveDataValidator` |
|---|---|---|
| Waktu | Runtime, setiap `Install`/`Remove` | Load dan verifikasi tulis |
| Objek | Satu kendaraan + custody | Seluruh `SaveData` |
| Menegakkan | Aturan *operasi* (§6.2–6.3), kepemilikan saat operasi (OWN-1…OWN-5) | Invarian *state* (I-1…I-9), termasuk keunikan global `vehicleId`/`partId` |
| Sumber kebenaran kepemilikan | `IPartCustody` (hanya lokasi sebuah `partId`) | `PartLedger.Build` dari state (satu-satunya implementasi keunikan) |
| Tahu tentang inventaris | **Tidak** | Ya (memeriksa `InventoryState` dan membangun ledger) |
| Bila melihat duplikasi | Menolak `Install` (`PartAlreadyMounted`/`PartNotInTransit`) | Melaporkan `state.id.duplicate`; save tidak dimuat |
| Hubungan | Mengandalkan ledger yang berasal dari save yang sudah lolos validator | Menghasilkan ledger yang dipakai `VehicleAssembly` |

Keduanya saling melengkapi: validator memastikan **titik awal** runtime tanpa kepemilikan ganda; `VehicleAssembly` dan `PartTransferService` menjaga agar **setiap operasi** tidak menciptakannya.


---

## 7. Kontrak Save

### 7.1 Berkas dan lokasi
- Direktori: `Application.persistentDataPath/saves/`.
- Berkas per slot `n` (mulai 1): `slot_<n>.json` (utama), `slot_<n>.json.tmp` (sementara), `slot_<n>.json.bak` (cadangan satu generasi sebelumnya).
- Karantina: `saves/corrupt/<timestampUtc>/` berisi **salinan** berkas yang gagal atau akan ditimpa dalam keadaan rusak (WP-4).
- Isi: `SaveData` (§4.9), JSON UTF-8. Hanya **state**; **tidak pernah** menyimpan definisi, ledger, referensi objek, atau path asset.

### 7.1a Status berkas dan aturan perlindungan tulis

Status sebuah berkas kandidat ditentukan **hanya** oleh evaluasi (§7.3 langkah 2):
- `Absent`, `Unreadable` (gagal baca/parse), `TooNew` (`schemaVersion` lebih baru dari yang didukung), `Invalid` (parse berhasil, tetapi gagal `SaveDataValidator`), atau `Valid`.

Aturan perlindungan tulis (WP) — semua jalur tulis dan recovery harus mematuhinya:
- **WP-1** Berkas berstatus `Valid` tidak pernah ditimpa oleh sumber yang bukan `Valid`.
- **WP-2** Target `Valid` hanya boleh ditimpa oleh sumber `Valid` dengan `saveCounter` **lebih tinggi** (promosi save normal) atau yang identik byte-per-byte.
- **WP-3** `.bak` hanya diperbarui dari `.json` yang `Valid` pada saat itu; tidak pernah dari berkas rusak atau belum diverifikasi.
- **WP-4** Sebelum berkas **non-Valid yang ada** ditimpa atau dihapus (recovery, pembersihan `.tmp` rusak), salin dulu ke karantina.
- **WP-5** `.tmp` dan `.bak` tidak dihapus sampai `.json` hasil promosi/recovery terbukti `Valid` lewat baca ulang. Alur normal **tidak pernah** menghapus `.bak`.
- **WP-6** Operasi load hanya boleh memodifikasi disk untuk: recovery (§7.3 langkah 4) dan pembersihan `.tmp` usang (langkah 7). Selain itu load hanya membaca.
- **WP-7** Pemilihan memakai status `Valid` dan `saveCounter`; `saveCounter` pada berkas non-Valid **diabaikan** (berkas rusak dengan counter besar tidak berpengaruh).
- **WP-8** Promosi menyalin **byte yang sama** dengan yang telah diverifikasi (bukan serialisasi ulang), lalu membaca ulang target untuk verifikasi.

### 7.2 Penulisan (urutan aman)

Pemicu: aksi simpan manual, keluar dari garasi, `OnApplicationPause(true)`, `OnApplicationQuit`, dan autosave periodik di titik aman bila state `dirty` (interval = hipotesis). Android dapat mematikan proses tanpa callback, sehingga autosave periodik mengurangi kehilangan progres.

1. **Prasyarat:** tidak ada save/load lain berjalan (§7.2a); `PartLedger.InTransitCount == 0`; `PartTransferService.IsTransactionActive == false` dan `IntegrityFault == false`; `PartLedger.VerifyAgainst` tanpa Error. Jika tidak terpenuhi: batal, log Error, **jangan menyentuh berkas apa pun**; state tetap `dirty`.
2. `candidateCounter = lastCounter + 1`; tuliskan ke `SaveData.saveCounter` pada data yang diserialisasi (`lastCounter` baru diperbarui setelah langkah 7).
3. Serialisasi seluruh `SaveData` ke byte di main thread (snapshot konsisten) dan catat `serialAtSnapshot = PartTransferService.CommitSerial`.
4. Tulis byte ke `.tmp`, flush ke penyimpanan (`FileStream.Flush(true)`), tutup. Bila `.tmp` lama ada, ia sisa save sebelumnya: salin ke karantina bila **non-Valid** (WP-4), lalu timpa.
5. **Verifikasi `.tmp`:** baca ulang, bandingkan dengan byte langkah 3, parse, jalankan `SaveDataValidator` (§6.9). Gagal → hapus `.tmp` **saja**, laporkan gagal simpan; `.json` dan `.bak` tidak tersentuh.
6. **Promosi** (WP-1…WP-3):
   a. Evaluasi `.json` saat ini.
   b. Jika `.json` `Valid`: jadikan `.bak`. Boleh memakai `File.Replace(tmp, main, bak)` (mengganti utama dengan `.tmp` sekaligus memindahkan utama lama menjadi `.bak`) bila tersedia. Jika tidak tersedia: salin `.json` → `.bak`, lalu salin `.tmp` → `.json` (overwrite).
   c. Jika `.json` **tidak** `Valid` (rusak atau tidak ada): **jangan menyentuh `.bak`** dan jangan memakai `File.Replace` (akan menimpa `.bak` dengan berkas rusak). Salin `.json` yang rusak ke karantina (bila ada), lalu salin `.tmp` → `.json`.
7. **Verifikasi `.json`:** baca ulang, bandingkan dengan byte langkah 3, validasi. Sukses → hapus `.tmp`, perbarui `lastCounter`, dan hapus tanda `dirty` **hanya bila** `CommitSerial == serialAtSnapshot` (tidak ada commit baru sejak snapshot). Gagal → **jangan menghapus `.tmp`** (ia masih `Valid` dan lebih baru); laporkan; load berikutnya memulihkan dari `.tmp` (matriks §7.3).
8. Error I/O (disk penuh, izin): berkas yang ada tidak dihapus; laporkan ke pemain; state tetap `dirty`; coba lagi pada pemicu berikutnya.

Perilaku API pada langkah 4 dan 6 di Android **belum diverifikasi** (OQ-7).

### 7.2a Single-flight (mencegah save bersamaan)
- **SS-1** Hanya satu operasi `Save` atau `Load` aktif per slot (guard `isBusy` di `SaveService`).
- **SS-2** Permintaan save saat `isBusy` tidak dijalankan paralel: ditandai `pendingSave = true` dan dijalankan **sekali** setelah operasi berjalan selesai, memakai state **terbaru** pada saat itu (permintaan menumpuk digabung).
- **SS-3** `Load` saat `Save` berjalan (dan sebaliknya) ditolak dan dilaporkan.
- **SS-4** Fase awal: `Save` dan `Load` adalah satu pemanggilan sinkron di main thread, sehingga callback Unity (mis. `OnApplicationPause`) tidak dapat menyela. `isBusy` tetap wajib untuk pemicu bersarang (mis. handler yang meminta save saat save berjalan). Bila kelak I/O dipindah ke thread lain: serialisasi snapshot tetap di main thread dan I/O dilindungi `SemaphoreSlim(1,1)`; perubahan itu memerlukan keputusan baru.
- **SS-5** `OnApplicationPause`/`OnApplicationQuit` memakai jalur save yang sama (tanpa jalur khusus).
- **SS-6** Asumsi satu proses; tidak ada file-lock lintas proses.

### 7.2b Pause, quit, dan penghentian paksa

| Peristiwa | Perilaku |
|---|---|
| `OnApplicationPause(true)` | Bila `dirty`: jalankan save (§7.2) **sinkron di dalam callback** dengan `reason = Pause`. Prasyarat gagal → lewati, log, tetap `dirty`. Tidak ada jalur menulis `.json` yang melewati prasyarat |
| `OnApplicationPause(false)` (kembali) | Tidak menyimpan, tidak mengubah berkas |
| `OnApplicationQuit` | Sama dengan pause(true); **tidak dijamin** dipanggil di Android |
| `OnApplicationFocus(false)` | Tidak memicu save |
| Proses dihentikan sistem tanpa callback | Tidak ada aksi. Saat start berikutnya recovery memakai matriks §7.3; progres sejak save terakhir hilang (dibatasi autosave periodik) |
| Pause saat transaksi berjalan | Tidak dapat terjadi pada transaksi sinkron (§6.8.6). Bila `InTransitCount != 0` terdeteksi (bug), save dilewati dan berkas tak tersentuh |
| Pause saat save sedang berjalan | Tidak dapat menyela I/O sinkron; pemicu bersarang digabung (SS-2) |
| Pause saat load | Tidak dapat menyela load sinkron |
| Pause saat `IntegrityFault` | Save dilewati; berkas valid terakhir tetap utuh |
| Batas waktu OS di callback pause | Tidak diketahui. Payload dijaga kecil dan durasi save diukur (H-9). Jika proses dimatikan di tengah penulisan, matriks §7.3 menjamin ada berkas valid (desain; belum diuji, UA-9) |

### 7.3 Pembacaan dan recovery
1. Jika `isBusy` → tolak.
2. **Evaluasi tiga kandidat** (`.json`, `.tmp`, `.bak`) menjadi status §7.1a. Tiap kandidat: baca byte → parse → migrasi pada salinan memori bila `schemaVersion` lebih lama → `SaveDataNormalizer.Normalize` → `SaveDataValidator.Validate`. Hasil `Valid` membawa `PartLedger`-nya sendiri.
3. **Pilih** kandidat `Valid` dengan `saveCounter` tertinggi; bila seri, prioritas `.json` > `.tmp` > `.bak` (WP-7).
4. Bila kandidat terpilih **bukan** `.json` (recovery): muat dari kandidat itu. Setelah berhasil dimuat: bila `.json` ada dan non-Valid, salin ke karantina (WP-4); lalu salin byte kandidat → `.json` (WP-8), baca ulang dan verifikasi (WP-5). Jangan menghapus kandidat lain. Catat di log dan beri tahu pemain bahwa progres dipulihkan dari cadangan.
5. Bila **tidak ada** kandidat `Valid`: **jangan menimpa atau menghapus apa pun** (WP-1, WP-6). Salin semua berkas yang ada ke `saves/corrupt/<timestampUtc>/`. Jika ada yang `TooNew`, tampilkan pesan bahwa save berasal dari versi game yang lebih baru. Tawarkan permainan baru di slot lain.
6. Migrasi (§7.5) hanya pada salinan di memori. `.bak` tetap berversi lama sampai save berikutnya sukses sehingga rollback aplikasi aman.
7. Setelah `.json` terbukti `Valid` dan berkounter tertinggi: `.tmp` yang tidak lebih baru dihapus; bila `.tmp` itu non-Valid, salin ke karantina terlebih dahulu (WP-4). `.bak` tidak dihapus (WP-5).
8. ID definisi tidak dikenal: lihat §7.4.

**Matriks recovery** (titik proses berhenti saat menyimpan, atau kerusakan berkas → keadaan → hasil load):

| # | Situasi | `.json` | `.tmp` | `.bak` | Hasil load |
|---|---|---|---|---|---|
| R1 | Berhenti saat menulis `.tmp` (langkah 4) atau disk penuh | valid (N) | terpotong/invalid | valid atau tidak ada | `.json`; `.tmp` disalin ke karantina lalu dihapus |
| R2 | `.tmp` sudah valid, belum promosi (langkah 5–6) | valid (N) | valid (N+1) | valid/tidak ada | `.tmp` (counter lebih tinggi) → promosi ke `.json` |
| R3 | Berhenti saat menyalin `.json` → `.bak` (langkah 6b) | valid (N) | valid (N+1) | terpotong | `.tmp`; `.bak` invalid tidak memengaruhi pilihan |
| R4 | Berhenti saat menyalin `.tmp` → `.json` (langkah 6b/6c) | terpotong | valid (N+1) | valid (N) atau tidak ada | `.tmp`; `.json` terpotong dikarantina sebelum ditimpa |
| R5 | Setelah promosi, sebelum verifikasi/hapus `.tmp` (langkah 7) | valid (N+1) | valid (N+1) | valid (N) | `.json` (seri → `.json`); `.tmp` dihapus |
| R6 | Verifikasi `.json` gagal (langkah 7) | invalid | valid (N+1) | valid (N) | `.tmp`; `.json` dikarantina lalu ditimpa |
| R7 | `.json` rusak di luar proses save | invalid | tidak ada | valid (N) | `.bak`; pemain diberi tahu |
| R8 | `.json` valid (N), `.tmp` parse-OK tetapi gagal validator (mis. `partId` ganda) walau counter besar | valid (N) | invalid | valid/tidak ada | `.json` (WP-7); `.tmp` dikarantina lalu dihapus |
| R9 | `.json` valid (N), `.tmp` valid tetapi counter lebih rendah (basi) | valid (N) | valid (<N) | valid/tidak ada | `.json`; `.tmp` basi dihapus |
| R10 | `.json` rusak, `.tmp` rusak, `.bak` valid | invalid | invalid | valid (N-1) | `.bak`; keduanya dikarantina sebelum `.json` ditimpa |
| R11 | Semua invalid atau tidak ada | invalid | invalid | invalid | Karantina + pesan; **tidak ada yang ditimpa** |
| R12 | `.json` `TooNew` | TooNew | — | — | Pesan versi; tidak ada yang diubah (kecuali kandidat lain yang `Valid` dipilih sesuai langkah 3) |

Matriks ini adalah **desain**, belum teruji (ARCHITECTURE §15, UA-9).

### 7.4 ID tidak dikenal
`definitionId` yang tidak ada di catalog (mis. konten dihapus/diganti nama) → dilaporkan sebagai Error; entri **tidak dihapus** dari berkas dan **dikarantina** (tetap tersimpan utuh, tidak dimuat ke gameplay). Mekanisme karantina dirinci saat implementasi `SaveService` (Fase 2/3); sampai saat itu perilaku default adalah menolak memuat dan **tidak menimpa** berkas.

### 7.5 Versi dan migrasi
- `schemaVersion` awal = **1**. Penambahan field opsional dengan default aman boleh tanpa kenaikan versi; semua perubahan lain menaikkan versi.
- Setiap kenaikan menambah fungsi murni `MigrateVnToVn+1` dan uji kasusnya.
- Mengganti nama ID definisi memerlukan entri migrasi yang memetakan ID lama → baru.

### 7.6 Contoh (diringkas)
```json
{
  "schemaVersion": 1,
  "savedAtUtc": "2026-12-16T09:30:00Z",
  "saveCounter": 42,
  "vehicles": [
    {
      "vehicleId": "3f2a9c1e5b7d4a08b1c2d3e4f5a6b7c8",
      "definitionId": "vehicle.sedan_basic",
      "odometerKm": 84210.5,
      "slots": [
        { "slotId": "body.hood", "part": {
            "partId": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
            "definitionId": "part.body.hood_basic",
            "condition": 0.8, "dirt": 0.3 } },
        { "slotId": "engine_bay.radiator", "part": null }
      ]
    }
  ],
  "inventory": { "parts": [] }
}
```

---

## 8. Terminologi Baku

| Istilah | Arti |
|---|---|
| **Definition** | Data statis read-only dari file konten (`VehicleDefinition`, `PartDefinition`, …) |
| **State** | Data runtime yang berubah dan disimpan (`VehicleState`, `PartInstance`, …) |
| **Instance** | Satu objek runtime berID GUID |
| **Slot** | Titik pemasangan pada definisi kendaraan |
| **Catalog** | Kumpulan definisi yang dimuat (`DefinitionCatalog`) |
| **Fitment key** | String kecocokan antara slot dan part |
| **Access blocker** | Slot yang harus kosong agar slot lain dapat dikerjakan |
| **Unity layer** | Kode yang boleh memakai UnityEngine (`Assembly-CSharp`, namespace `UML.Unity.*`) |
| **Domain** | `UML.Core`, `UML.Data`, `UML.Vehicle` |
| **Ledger** | `PartLedger`: indeks runtime `partId → lokasi`, diturunkan dari state |
| **InTransit** | Lokasi sementara part di dalam satu transaksi sinkron (di antara slot dan inventaris) |
| **Transaksi** | Satu panggilan sinkron `PartTransferService` dengan rollback/kompensasi |
| **Custody** | `IPartCustody`: antarmuka sempit kepemilikan part yang dilihat `VehicleAssembly`; tanpa pengetahuan tentang inventaris |
| **SaveDataValidator** | Gerbang validasi global save (struktur, unik `vehicleId`/`partId`, per-kendaraan, inventaris) |
| **WP** | Aturan perlindungan tulis save (§7.1a) |
| **Titik commit** | Saat semua mutasi transaksi selesai dan invarian terpenuhi; setelahnya tidak ada rollback dan event boleh dikirim (§6.8.4) |
| **TransactionalEventBus** | Pembungkus `IEventBus` yang menahan event sampai commit dan membuangnya saat rollback (§3.2) |

---

## 9. Riwayat Perubahan Kontrak

| Versi | Tanggal | Perubahan |
|---|---|---|
| 0.1 | 2026-12-16 | Draf awal Fase 1 |
| 0.2 | 2026-12-16 | Revisi cross-review #1. §3.2: snapshot dispatch, copy-on-write, exception, publish bersarang, `IDeferredQueue`/`DeferredQueue` (E-1…E-11, DQ-1…DQ-4). §4.8: `IDefinitionCatalog` memperoleh properti enumerasi. §4.9: `SaveData.saveCounter`. §6.1–6.2: `AssemblyError.PartNotInTransit`, ctor `VehicleAssembly` menerima `PartLedger`, langkah kepemilikan, V-7…V-9. §6.4: validator tiga tahap (struktur, konten, simulasi ketercapaian). §6.5: I-4 ditegakkan ledger. §6.6: `CreateStock` menerima `PartLedger`. §6.7–6.8: event transaksi, `PartLedger`, `PartTransferService`, matriks kegagalan. §7: penulisan aman, single-flight, recovery `.tmp`/`.bak`. **Perubahan merusak (breaking):** signature `VehicleAssembly`, `VehicleFactory.CreateStock`, `IDefinitionCatalog`; belum ada kode atau save yang bergantung padanya sehingga tidak diperlukan migrasi. |
| 0.3 | 2026-12-16 | Revisi cross-review #2. **Baru:** §6.9 `SaveDataValidator` + `SaveDataNormalizer` + `SaveValidationResult` (gerbang validasi global; unik `vehicleId` I-8 dan `partId` I-4; I-9 format ID); §6.8.1 `IPartCustody` (antarmuka sempit untuk `VehicleAssembly`/`VehicleFactory`, tanpa pengetahuan inventaris); §6.4 `TryComputeOrder`, `DefinitionCatalogValidator.ValidateAll`, `CatalogValidationReport`; §6.5 pemetaan invarian → penegak dan perbandingan `VehicleStateValidator` vs `SaveDataValidator`; §6.8.2–6.8.7 tanggung jawab orkestrator, guard transaksi bersarang, tabel rollback, batas transaksi vs save, risiko sisa; §7.1a aturan perlindungan tulis WP-1…WP-8; §7.2b perilaku pause/quit/kill; §10 kasus uji kontrak. **Diubah:** `AssemblyError.InvalidPartInstance` (§6.1, langkah 2 baru di §6.2; langkah lama bergeser +1, kepemilikan = langkah 5); `VehicleAssembly` menerima `IPartCustody` (bukan `PartLedger`); `VehicleFactory.CreateStock` menerima `IPartCustody`; `TransferError.TransactionInProgress` dan `PartTransferService.IsTransactionActive`; E-10 berlaku untuk kendaraan mana pun; §7.2–7.3 ditulis ulang (verifikasi `.tmp`/`.json`, promosi tidak menimpa `.bak` dengan berkas rusak, matriks R1–R12); kode isu baru `state.value_invalid`, `save.*`. **Perubahan merusak (breaking):** signature `VehicleAssembly`, `VehicleFactory.CreateStock`, penomoran langkah §6.2; belum ada kode atau save yang bergantung padanya sehingga tidak diperlukan migrasi. |
| 0.4 | 2026-12-16 | Revisi cross-review #3. **Baru:** §3.2 `TransactionalEventBus` + TE-1…TE-8; §6.8.4 definisi **titik commit** dan aturan kapan event boleh dipublikasikan (hanya setelah commit; rollback/kompensasi membuang event); §6.9.1 batas tanggung jawab `VehicleAssembly` vs `SaveDataValidator`; §10.8 ringkasan kepemilikan ganda lintas lapisan dan TC-O01…O05. **Diubah:** §6.8.4–6.8.7 ditulis ulang (event ditahan selama transaksi sehingga handler tidak pernah melihat `InTransit`; risiko sisa menyempit), `PartTransferService` menerima `TransactionalEventBus`, `V-1`, LD-5, `state.id.duplicate` kini satu isu per `partId` dengan semua lokasi; matriks kegagalan §6.8.5 bertambah kolom event; TC-T01/T06/T09 disesuaikan. **Tes baru:** TC-D13…D17, TC-D24…D28 (graf parent/blocker), TC-T13…T19 (commit/event), TC-S16…S18 (duplikasi antar-slot, antar-kendaraan, inventaris). **Perubahan merusak (breaking):** konstruktor `PartTransferService`; belum ada kode yang bergantung. |
| 0.5 | 2026-12-16 | Revisi cross-review #4. **P0 rollback/atomisitas:** §6.1 V-1 ditulis ulang (urutan tetap: validasi → custody → penugasan slot → publish; langkah yang dapat melempar sebelum yang tidak dapat gagal; pembalikan custody bila penugasan slot gagal; semantik exception dari publish) dan V-11; LD-8 (atomisitas custody/ledger); §6.8.4 ditulis ulang: `IAssemblyRevert` (`RevertInstall`/`RevertRemove`, RV-1…RV-4), snapshot terbatas, rollback **berbasis observasi** R1–R4 untuk pasang dan lepas, verifikasi identitas R4, aturan kegagalan rollback (`IntegrityFault` dan tidak ada klaim rollback sukses), tabel titik kegagalan → pembalikan (termasuk `VerifyAgainst` gagal setelah `Install` sukses), `CommitSerial` untuk penanda `dirty`; §6.8.5 matriks diperbarui; §6.8.8 seam injeksi kegagalan (`ITransactionProbe`, `TransferStage`, `AssemblyStage`); operasi internal ledger menjadi `MoveInventoryToTransit`/`MoveTransitToInventory`. **P1 arah graf:** §6.4 konvensi eksplisit sisi `Y → X` = `Y` dilepas lebih dulu, algoritma Kahn standar langkah demi langkah, `assemblyOrder` = kebalikan, bukti struktural diperbaiki, penelusuran contoh. **Tes baru:** TC-D30…D41 (urutan aktual, replay, kontrol negatif arah), TC-F01…F16 (pasang), TC-F20…F32 (lepas), TC-F40…F46 (properti lintas kasus); TC-D24, TC-T06, TC-T07 disesuaikan. **Perubahan merusak (breaking):** kompensasi lepas kini memakai `RevertRemove` (bukan `Install`); `PartTransferService.CommitSerial` ditambahkan; belum ada kode yang bergantung. |
| 0.6 | 2026-12-16 | Revisi cross-review #5 (exception safety). **§6.8.4:** struktur `try/finally` bertingkat A/B/C (flag `IsTransactionActive` direset di lapisan terluar yang tidak memanggil apa pun yang dapat melempar; pembersihan event di lapisan B dengan `try/catch` sendiri; rollback state di lapisan C), titik commit tidak dapat terpotong (`committed` dan `CommitSerial` ditugaskan lebih dulu), prioritas exception (asli > sekunder), perilaku bila `events.Commit()` gagal di tengah pengiriman (tanpa rollback; `Ok` dengan `EventsIncomplete`). **§3.2:** aturan `TransactionalEventBus` TE-3…TE-5 diperjelas dan TE-9…TE-13 baru (invarian `IsBuffering`/buffer setelah `Commit`/`Rollback` kembali atau melempar; buffer dilepas sebelum pengiriman; semua event dicoba; tanpa pengiriman ulang; **at-most-once best-effort, exactly-once tidak dijanjikan**). **§6.8.3:** `TransferResult.EventsIncomplete`. **§6.8.5–§6.8.7:** matriks dan risiko diperbarui; `CommitSerial` menjadi sumber kebenaran `dirty`. **§7.2:** `serialAtSnapshot` dan syarat penghapusan `dirty`. **Tes baru:** §10.10 TC-E01…E10, TC-E20…E28, TC-E30…E35. **Perubahan merusak (breaking):** `TransferResult` memperoleh `EventsIncomplete`; belum ada kode yang bergantung. |
| 0.7 | 2026-12-16 | Revisi cross-review #6 (kegagalan logger). **Baru:** §3.1a `SafeLog` (stateless, tidak pernah melempar; menelan exception dari konstruksi pesan dan `ILog`) dengan LG-1…LG-8: semua logging domain wajib lewat `SafeLog`; **state dulu, log kemudian**; blok `catch` pada jalur sensitif hanya menyimpan exception, menyetel flag, dan memanggil `SafeLog`; logging gagal tidak menghentikan loop, tidak menggantikan exception asli, tidak mengubah hasil, tidak mencegah reset `IsTransactionActive`/`IsBuffering`/buffer. **Diubah:** E-8, E-9, DQ-3, TE-10 (loop flush selalu mencoba semua event walau logger gagal) memakai `SafeLog`; TE-14 baru (tidak ada logging sebelum buffer dilepas; `Rollback` tidak mencatat apa pun); §6.8.4 lapisan B/C dan prioritas exception menegaskan bahwa exception logger tidak dapat menggantikan exception asli; §6.8.5 matriks diperbarui; §1 konvensi logging. **Tes baru:** §10.11 TC-L01…L17 (termasuk tiga kasus wajib: `inner.Publish` + `ILog.Error` sama-sama melempar; exception asli + `Rollback` gagal + logger gagal; logger gagal saat flush setelah commit). **Tidak ada perubahan merusak pada tanda tangan publik** selain penambahan `SafeLog`; belum ada kode yang bergantung. |

---

## 10. Kasus Uji Kontrak (spesifikasi)

**Status: seluruh kasus ini adalah spesifikasi. Belum diimplementasikan dan belum dijalankan.** Mereka menjadi dasar unit test domain (ARCHITECTURE §12.4: T-1/T-2) dan tidak boleh dikutip sebagai bukti bahwa sesuatu sudah teruji.

**Fixture F-1** (asumsi uji, bukan konten §5): `vehicle.sedan_basic` dalam keadaan stock; inventaris kosong; alat tersedia `tool.wrench_set`; `part.electrical.spark_plug_std` dan `part.engine.i4_1500` mensyaratkan `tool.wrench_set`; part lain tanpa alat; semua `condition = 1`, `dirt = 0`; ledger dibangun dari state; catalog lolos `ValidateAll`.

### 10.1 Definisi: kasus mustahil (harus ditolak)

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-D01 | Slot X dengan penghalang = induk X | `def.slot.blocker_is_ancestor` (Error) dan `def.slot.removal_cycle` |
| TC-D02 | Dua slot saling menghalangi (A↔B) | `def.slot.removal_cycle` |
| TC-D03 | Siklus induk A→B→A | `def.slot.parent_cycle` |
| TC-D04 | `parentSlotId` menunjuk slot yang tidak ada / dirinya sendiri | `def.slot.parent_missing` |
| TC-D05 | `slotId` kembar | `def.slot.duplicate` |
| TC-D06 | Penghalang menunjuk slot yang tidak ada / dirinya sendiri | `def.slot.blocker_missing` |
| TC-D07 | Siklus campuran: A anak C, A dihalangi B, B dihalangi C | `def.slot.removal_cycle`; `Message` memuat jalur siklus |
| TC-D08 | Slot tanpa part kompatibel di catalog | `def.slot.no_compatible_part` |
| TC-D09 | Part kompatibel mensyaratkan tool yang tidak ada | `def.part.tool_missing` |
| TC-D10 | Default part pada slot anak, tetapi slot induk tanpa default | `def.slot.default_part_invalid` |
| TC-D11 | ID slot/kendaraan tidak sesuai §2.1 | `def.id.invalid` |
| TC-D12 | Definisi dengan Error masuk `ValidateAll` | Kendaraan ada di `RejectedVehicleIds`; kendaraan lain tetap `Usable` |
| TC-D13 | `parentSlotId == slotId` (induk dirinya sendiri) | `def.slot.parent_missing` |
| TC-D14 | Siklus empat simpul hanya dari penghalang (A→B→C→D→A) | `def.slot.removal_cycle` |
| TC-D15 | Saudara saling menghalangi: A dan B anak P; A dihalangi B dan B dihalangi A | `def.slot.removal_cycle` |
| TC-D16 | Cucu dihalangi kakeknya (leluhur dua tingkat) | `def.slot.blocker_is_ancestor` |
| TC-D17 | Penghalang duplikat pada satu slot | `def.slot.blocker_duplicate` (Warning); definisi tetap valid |

### 10.2 Definisi: kasus valid

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-D20 | `vehicle.sedan_basic` (§5) | Tanpa Error; `disassemblyOrder` dan `assemblyOrder` sesuai contoh §6.4; simulasi rakit dan bongkar sukses |
| TC-D21 | Induk dihalangi oleh anaknya sendiri (P dihalangi C, C anak P) | Valid (sisi arah sama, tidak ada siklus) |
| TC-D22 | Dua kendaraan dengan slotId sama (ID slot hanya unik per kendaraan) | Valid |
| TC-D23 | `TryComputeOrder` dipanggil dua kali | Urutan identik |
| TC-D24 | Berlian: A dihalangi B dan C; B dan C dihalangi D | Valid; `disassemblyOrder` = [D, B, C, A]; `assemblyOrder` = [A, C, B, D] |
| TC-D25 | Rantai induk empat tingkat, setiap slot dihalangi slot akar terpisah H (bukan leluhur) | Valid; H paling awal dibongkar dan paling akhir dipasang |
| TC-D26 | Induk dihalangi oleh cucunya (leluhur dihalangi keturunan) | Valid (sisi searah, tidak ada siklus) |
| TC-D27 | Slot tunggal tanpa induk dan tanpa penghalang | Valid |
| TC-D28 | Dua akar independen tanpa relasi | Valid; urutan ditentukan oleh perbandingan ordinal `slotId` |

**Urutan aktual (bukan hanya ada/tidaknya siklus).** Konvensi: sisi `Y → X` = `Y` dilepas lebih dulu; `disassemblyOrder` = Kahn standar (tie-break `slotId` ordinal terkecil); `assemblyOrder` = kebalikannya.

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-D30 | Bumper menghalangi radiator (dua slot: `bumper`, `radiator` dengan `radiator.accessBlockedBy = [bumper]`) | `disassemblyOrder` = [`bumper`, `radiator`]; `assemblyOrder` = [`radiator`, `bumper`] |
| TC-D31 | Mesin dengan satu anak busi, tanpa penghalang | `disassemblyOrder` = [`plug`, `engine`]; `assemblyOrder` = [`engine`, `plug`] |
| TC-D32 | Rantai penghalang: A dihalangi B, B dihalangi C | `disassemblyOrder` = [C, B, A]; `assemblyOrder` = [A, B, C] |
| TC-D33 | Tie-break: dua slot independen `z.slot` dan `a.slot` | `disassemblyOrder` = [`a.slot`, `z.slot`]; `assemblyOrder` = [`z.slot`, `a.slot`] |
| TC-D34 | Berlian (TC-D24), penelusuran in-degree: D=0, B=1, C=1, A=2 | Keluar berurutan D, B, C, A |
| TC-D35 | `vehicle.sedan_basic`: in-degree awal (`body.hood` 0, `body.front_bumper` 0, `engine_bay.radiator` 1, `engine_bay.spark_plug_1` 1, `engine_bay.engine` 2) | Keluar persis: `body.front_bumper`, `body.hood`, `engine_bay.radiator`, `engine_bay.spark_plug_1`, `engine_bay.engine` |
| TC-D36 | **Replay bongkar:** terapkan `disassemblyOrder` sebagai urutan `Remove` pada F-1 stock dengan semua alat | Semua `Remove` sukses; kendaraan kosong |
| TC-D37 | **Replay rakit:** terapkan `assemblyOrder` sebagai urutan `Install` (part default) pada kendaraan kosong dengan semua alat | Semua `Install` sukses; kendaraan sama dengan stock |
| TC-D38 | **Kontrol negatif arah:** gunakan `assemblyOrder` sebagai urutan `Remove` pada F-1 stock | Langkah pertama (`engine_bay.engine`) gagal `ChildrenNotEmpty` |
| TC-D39 | **Kontrol negatif arah:** gunakan `disassemblyOrder` sebagai urutan `Install` pada kendaraan kosong | `body.front_bumper` dan `body.hood` sukses; `engine_bay.radiator` gagal `AccessBlocked` (Related = [`body.front_bumper`]) |
| TC-D40 | `TryComputeOrder` pada definisi bersiklus (TC-D02) | Mengembalikan `false`; kedua urutan null |
| TC-D41 | Untuk setiap definisi valid di §10.2, urutan dari `TryComputeOrder` direplay (TC-D36/D37) | Selalu sukses; konsisten dengan simulasi tahap C |

### 10.3 `Install`/`Remove` (F-1)

| ID | Langkah | Hasil yang diharapkan |
|---|---|---|
| TC-I01 | `Remove(body.hood)` | Sukses; part `InTransit`; `PartRemoved` terbit |
| TC-I02 | `Remove(engine_bay.spark_plug_1)` saat kap terpasang | `AccessBlocked`, Related = [`body.hood`] |
| TC-I03 | Lepas kap, lalu `Remove(engine_bay.spark_plug_1)` dengan `tool.wrench_set` | Sukses |
| TC-I04 | `Remove(engine_bay.engine)` saat busi dan kap terpasang | `ChildrenNotEmpty` (didahulukan atas `AccessBlocked`), Related = [`engine_bay.spark_plug_1`] |
| TC-I05 | Lepas kap dan busi, lalu `Remove(engine_bay.engine)` | Sukses |
| TC-I06 | `Remove(engine_bay.spark_plug_1)` tanpa `tool.wrench_set` (kap sudah lepas) | `MissingTool`, Related = [`tool.wrench_set`] |
| TC-I07 | `Remove` pada slot kosong | `SlotEmpty` |
| TC-I08 | `Remove("slot.tidak_ada")` | `UnknownSlot` |
| TC-I09 | Engine terlepas, kap terpasang kembali, `Install(engine_bay.engine, engine)` | `AccessBlocked`, Related = [`body.hood`] |
| TC-I10 | Slot busi kosong dan slot mesin kosong, `Install(engine_bay.spark_plug_1, plug)` | `ParentNotMounted` (didahulukan atas `AccessBlocked`) |
| TC-I11 | `Install` part kategori Cooling ke slot mesin | `CategoryMismatch` |
| TC-I12 | `Install` part kategori benar tetapi `fitmentKeys` tidak memuat fitment slot | `FitmentMismatch` |
| TC-I13 | `Install` ke slot terisi | `SlotOccupied` |
| TC-I14 | `Install` tanpa alat yang disyaratkan | `MissingTool` |
| TC-I15 | `Install` dengan `partId = "abc"` | `InvalidPartInstance` |
| TC-I16 | `Install` dengan `condition = 1.5`, `condition = NaN`, atau `dirt = -0.1` | `InvalidPartInstance` (masing-masing) |
| TC-I17 | `Install` dengan `definitionId` yang tidak ada di catalog | `UnknownPartDefinition` |
| TC-I18 | `Install` dengan `part == null` | `ArgumentNullException` |
| TC-I19 | `Install` part yang masih `Inventory` di ledger (tanpa transaksi) | `PartNotInTransit`; inventaris dan ledger tidak berubah |
| TC-I20 | `Install` part yang ledger-nya `VehicleSlot` (kendaraan ini atau lain) | `PartAlreadyMounted` |
| TC-I21 | `Install` klon `PartInstance` (objek lain, `partId` sama dengan part terpasang) | `PartAlreadyMounted` (OWN-3) |
| TC-I22 | Slot tidak ada **dan** `partId` tidak valid | `UnknownSlot` (urutan langkah 1 sebelum 2) |
| TC-I23 | `CanInstall` untuk part yang masih di inventaris, aturan lain terpenuhi | Sukses (V-9; langkah 5 dilewati) |
| TC-I24 | `CanInstall` dengan `partId` tidak valid | `InvalidPartInstance` (langkah 2 tetap dijalankan) |
| TC-I25 | Bongkar-penuh lalu rakit-penuh sesuai `disassemblyOrder`/`assemblyOrder` F-1 | Semua operasi sukses; kendaraan kembali identik dengan stock |
| TC-I26 | Setelah `Install`/`Remove` sukses | Urutan commit: state → custody → event (diverifikasi lewat handler yang membaca state dan custody) |
| TC-I27 | Handler `PartInstalled` memanggil `Install` pada kendaraan yang sama | `InvalidOperationException` (V-5) tertangkap EventBus; state tidak rusak |
| TC-I28 | Ledger tidak cocok dengan state saat `Remove` | `InvalidOperationException` (V-10) |

### 10.4 Transaksi inventaris (F-1 + inventaris berisi part uji)

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-T01 | `InstallFromInventory` sukses | Inventaris −1; custody `VehicleSlot`; event terkirim **setelah commit** dengan urutan `PartInstalled`, `PartTakenFromInventory` |
| TC-T02 | `InstallFromInventory` ditolak aturan | `Rejected`; part kembali ke **indeks semula**; ledger `Inventory`; tidak ada event |
| TC-T03 | `InstallFromInventory` untuk part yang terpasang di kendaraan | `PartNotInInventory`; tidak berubah |
| TC-T04 | `RemoveToInventory` sukses | Slot kosong; inventaris +1; ledger `Inventory`; event `PartRemoved`, `PartStoredInInventory` |
| TC-T05 | `RemoveToInventory` ditolak aturan | `Rejected`; tidak berubah; tanpa event |
| TC-T06 | Penambahan ke inventaris gagal (disimulasikan) | R-seq (termasuk `RevertRemove`); keadaan akhir identik dengan awal (R4 lulus); **tidak ada event terkirim** (buffer dibuang) |
| TC-T07 | Pembalikan (rollback) juga gagal (disimulasikan) | `InternalFault`; `IntegrityFault = true`; tidak ada klaim rollback sukses; `SaveService` menolak save |
| TC-T08 | Exception di `Install` | Rollback lalu exception dilempar ulang; state identik dengan awal |
| TC-T09 | Handler `PartRemoved` (berjalan saat flush) memeriksa state | Saat handler berjalan, `InTransitCount == 0` dan inventaris sudah memuat part; handler tidak pernah melihat part `InTransit` |
| TC-T10 | Transaksi dipanggil dari dalam transaksi | `TransactionInProgress`; tanpa efek |
| TC-T11 | Setelah setiap kasus T01–T10 | `InTransitCount == 0` (kecuali T07), `PartLedger.VerifyAgainst` tanpa Error |
| TC-T12 | Pemindahan antar-kendaraan: `RemoveToInventory(A)` lalu `InstallFromInventory(B)` | Dua transaksi sukses; part tidak pernah di dua tempat |
| TC-T13 | Transaksi gagal/rollback (T02, T05, T06, T08) | Pengamat tidak menerima satu event pun |
| TC-T14 | Transaksi sukses | Tidak ada event diterima **sebelum** titik commit; semua event diterima setelahnya secara FIFO |
| TC-T15 | Handler melempar exception saat flush | Commit tidak dibatalkan; handler lain menerima event; state tetap committed |
| TC-T16 | Handler memanggil `PartTransferService` saat flush | `TransactionInProgress`; tanpa efek |
| TC-T17 | `Commit()`/`Rollback()` tanpa `BeginTransaction()` | `InvalidOperationException` (TE-5) |
| TC-T18 | `VerifyAgainst` gagal sebelum commit (build development, disimulasikan) | `IntegrityFault`; tidak ada event; save ditolak |
| TC-T19 | Rollback tidak menandai state `dirty`; commit menandainya | `dirty` hanya berubah setelah commit |

### 10.5 `SaveDataValidator` / `PartLedger`

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-S01 | `partId` sama di dua kendaraan | `state.id.duplicate`; `IsValid = false`; `Ledger = null` |
| TC-S02 | `partId` sama di kendaraan dan inventaris | `state.id.duplicate` |
| TC-S03 | `partId` sama dua kali dalam inventaris | `state.id.duplicate` |
| TC-S04 | `vehicleId` sama pada dua kendaraan | `state.id.duplicate` |
| TC-S05 | `partId` bukan GUID "N" (mis. huruf besar, ber-tanda hubung, panjang salah) | `state.id.invalid` |
| TC-S06 | Part inventaris dengan `definitionId` tidak dikenal | `state.part_definition_missing` |
| TC-S07 | `condition = 1.5` di inventaris | Setelah `Normalize`: di-clamp menjadi 1, Warning `state.value_out_of_range`; save tetap valid |
| TC-S08 | `condition = NaN` | `state.value_invalid` (Error) |
| TC-S09 | `saveCounter = -1` | `save.counter_invalid` |
| TC-S10 | `vehicles = null` setelah normalisasi dilewati (defensif) | `save.structure_invalid`; tahap lain tidak dijalankan |
| TC-S11 | `schemaVersion` tidak sama dengan versi yang didukung (setelah migrasi) | `save.schema_unsupported` |
| TC-S12 | Save valid: satu kendaraan, inventaris berisi part unik | `IsValid = true`; `Ledger.Count` = jumlah semua part; `InTransitCount = 0` |
| TC-S13 | Kendaraan merujuk definisi yang ditolak `ValidateAll` | `state.definition_missing` |
| TC-S14 | Temuan pada kendaraan tidak diulang oleh `SaveDataValidator` (tidak ada isu ganda untuk kasus per-kendaraan) | Satu isu per pelanggaran |
| TC-S15 | `PartLedger.VerifyAgainst` setelah state diubah di luar jalur sah | `state.ledger_mismatch` |
| TC-S16 | `partId` sama di dua slot pada **kendaraan yang sama** (antar-slot) | `state.id.duplicate`; `Message` menyebut kedua slot |
| TC-S17 | Dua kendaraan yang masing-masing valid sendiri tetapi berbagi satu `partId` | `VehicleStateValidator` per kendaraan **tidak** melaporkan; `SaveDataValidator` melaporkan `state.id.duplicate` |
| TC-S18 | Satu `partId` muncul di tiga lokasi (kendaraan A, kendaraan B, inventaris) | **Satu** isu `state.id.duplicate` yang menyebut ketiga lokasi |

### 10.6 Save dan recovery Android (dengan sistem berkas tiruan)

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-R01…R12 | Setiap baris matriks §7.3 (R1–R12) | Hasil load sesuai kolom "Hasil load" |
| TC-R13 | `.json` valid (N) dan `.tmp` rusak dengan counter jauh lebih tinggi | `.json` dipilih (WP-7); `.json` byte-identik sebelum dan sesudah load |
| TC-R14 | Promosi saat `.json` rusak dan `.bak` valid | `.bak` tidak berubah (WP-3, langkah 6c); `.json` rusak dikarantina |
| TC-R15 | Promosi saat `.json` valid | `.bak` = byte `.json` lama; `.json` = byte `.tmp` yang diverifikasi (WP-8) |
| TC-R16 | Semua kandidat invalid | Semua berkas byte-identik sebelum dan sesudah load; salinan ada di karantina |
| TC-R17 | Verifikasi `.json` pasca-promosi gagal | `.tmp` tidak dihapus; load berikutnya memilih `.tmp` |
| TC-R18 | Prasyarat save gagal (`InTransitCount != 0`, `IntegrityFault`, `VerifyAgainst` gagal) | Tidak ada berkas disentuh; state tetap `dirty` |
| TC-R19 | Dua permintaan save berurutan saat `isBusy` | Dieksekusi **satu** save lanjutan dengan state terbaru (SS-2) |
| TC-R20 | `Load` diminta saat `Save` berjalan | Ditolak (SS-3) |
| TC-R21 | Kegagalan I/O di setiap langkah penulisan (disimulasikan) | Tidak ada berkas valid yang hilang atau tertimpa; state tetap `dirty` |

### 10.7 Pause dan penghentian

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-P01 | `OnApplicationPause(true)` saat `dirty` dan prasyarat terpenuhi | Save sinkron di dalam callback; `.json` baru valid |
| TC-P02 | `OnApplicationPause(true)` saat tidak `dirty` | Tidak ada penulisan |
| TC-P03 | Pause saat `InTransitCount != 0` (disimulasikan) | Save dilewati; berkas tak tersentuh |
| TC-P04 | Pause saat `IntegrityFault` | Save dilewati |
| TC-P05 | `OnApplicationPause(false)` | Tidak ada penulisan |
| TC-P06 | Penghentian paksa di tiap titik penulisan (langkah 4, 5, 6, 7) | Load berikutnya memenuhi matriks R1–R6 |
| TC-P07 | Save dipicu dari dalam handler saat save berjalan | Digabung (SS-2); tidak ada penulisan paralel |

### 10.8 Kepemilikan ganda: ringkasan lintas lapisan

Satu `partId` tidak boleh berada di dua tempat. Tabel ini memetakan setiap kombinasi ke kasus uji di lapisan load dan runtime.

| Kombinasi | Saat load (`SaveDataValidator`) | Saat runtime (`Install` / transaksi) |
|---|---|---|
| Antar-slot, kendaraan yang sama | TC-S16: `state.id.duplicate` | TC-I20: `Install` part yang sudah `VehicleSlot` di slot lain → `PartAlreadyMounted` |
| Antar-kendaraan | TC-S01, TC-S17: `state.id.duplicate` | TC-I20 (kendaraan lain); TC-T03: `InstallFromInventory` → `PartNotInInventory` |
| Inventaris ↔ kendaraan | TC-S02: `state.id.duplicate` | TC-I19: `Install` langsung → `PartNotInTransit`; TC-T03 |
| Dalam inventaris | TC-S03: `state.id.duplicate` | TC-O01 |
| Klon objek berisi `partId` sama | — | TC-I21: `PartAlreadyMounted` (OWN-3) |
| Tiga lokasi atau lebih | TC-S18: satu isu, semua lokasi | — |

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-O01 | `RegisterNewInSlot` / pendaftaran part baru dengan `partId` yang sudah ada | `InvalidOperationException` |
| TC-O02 | `InstallFromInventory` dua kali berturut-turut untuk `partId` yang sama | Pertama sukses; kedua `PartNotInInventory` |
| TC-O03 | `CommitInstalled` untuk part yang lokasinya bukan `InTransit` | `InvalidOperationException` |
| TC-O04 | `CommitRemoved` dengan `vehicleId`/`slotId` yang tidak sesuai lokasi tercatat | `InvalidOperationException` |
| TC-O05 | Setelah rangkaian transaksi acak (urutan sah) pada dua kendaraan dan inventaris | `PartLedger.VerifyAgainst` tanpa Error; setiap `partId` tepat satu lokasi; jumlah total part konstan |

### 10.9 Injeksi kegagalan per tahap mutasi (rollback)

Memakai probe/fake (§6.8.8). **Oracle identitas:** sebelum setiap kasus, ambil salinan mendalam `VehicleState` semua kendaraan, `InventoryState` (isi **dan urutan**), dan seluruh lokasi `PartLedger`; setelah kasus, bandingkan. Properti yang harus selalu benar: **hasil tidak pernah "rollback sukses" bila state tidak identik; bila tidak identik maka `IntegrityFault == true`.** Pada kasus rollback sukses, tidak ada event terkirim.

**Pasang (`InstallFromInventory`)**

| ID | Titik kegagalan yang disuntikkan | Hasil yang diharapkan |
|---|---|---|
| TC-F01 | `Snapshot` melempar | Tidak ada mutasi; exception diteruskan; identik; `IntegrityFault = false` |
| TC-F02 | `InventoryRemoved` melempar | R3 mengembalikan part ke **indeks semula**; identik |
| TC-F03 | `LedgerInTransit` melempar | R2, R3; identik |
| TC-F04 | Di dalam `Install`: `AssemblyStage.Validated` melempar (sebelum mutasi) | Kendaraan tak berubah; R2, R3; identik |
| TC-F05 | Fake `IPartCustody.CommitInstalled` melempar | Custody atomik (LD-8); kendaraan tak berubah; R2, R3; identik |
| TC-F06 | `AssemblyStage.CustodyCommitted` melempar (sebelum penugasan slot) | `VehicleAssembly` membalik custody dan melempar ulang (V-1b); R2, R3; identik |
| TC-F07 | `AssemblyStage.SlotMutated` melempar (mutasi lengkap, sebelum publish) | R1 (`RevertInstall`), R2, R3; identik |
| TC-F08 | `AssemblyStage.Published` melempar | R1, R2, R3; identik |
| TC-F09 | `VehicleInstalled` melempar (setelah `Install` sukses) | R1, R2, R3; identik; tanpa event |
| TC-F10 | `EventBuffered` melempar | R1, R2, R3; identik; tanpa event |
| TC-F11 | `VerifyAgainst` mengembalikan Error (build development) | `Install` sudah berhasil sebelum `VerifyAgainst` gagal. Pembalikan best-effort R1–R3 (termasuk `RevertInstall` yang melepas part dari `VehicleState`) dijalankan, **dan** `IntegrityFault = true`; hasil `InternalFault`; **tidak ada klaim rollback sukses**; tanpa event; save diblokir |
| TC-F12 | `VerifyAgainst` melempar | Sama dengan TC-F11 |
| TC-F13 | `CommitPoint` tercapai lalu probe melempar | Tidak ada rollback; state committed; `CommitSerial` +1; event tetap terkirim (`finally`); exception diteruskan; `IntegrityFault = false` |
| TC-F14 | `RollbackStep1` melempar (mis. `RevertInstall` gagal) setelah kegagalan asli | `IntegrityFault = true`; `InternalFault`; part di karantina memori; exception asli diteruskan; exception sekunder dilog; tidak ada klaim sukses |
| TC-F15 | `RollbackStep2` melempar | Sama dengan TC-F14 |
| TC-F16 | `RollbackStep3` merusak state (probe mengubah inventaris) sehingga R4 tidak identik | R4 terdeteksi; `IntegrityFault = true`; tidak ada klaim sukses |

**Lepas (`RemoveToInventory`)**

| ID | Titik kegagalan yang disuntikkan | Hasil yang diharapkan |
|---|---|---|
| TC-F20 | `Snapshot` melempar | Tidak ada mutasi; identik |
| TC-F21 | `AssemblyStage.Validated` melempar di dalam `Remove` | Tidak ada mutasi; identik |
| TC-F22 | Fake `IPartCustody.CommitRemoved` melempar | Custody atomik; slot tetap terisi; identik |
| TC-F23 | `AssemblyStage.CustodyCommitted` melempar | `VehicleAssembly` membalik custody dan melempar ulang; identik |
| TC-F24 | `AssemblyStage.SlotMutated` melempar (slot sudah kosong, custody `InTransit`) | R3 (`RevertRemove`); identik |
| TC-F25 | `AssemblyStage.Published` melempar | R3; identik |
| TC-F26 | `VehicleRemoved` melempar | R3; identik |
| TC-F27 | `InventoryAdded` melempar (inventaris +1, ledger masih `InTransit`) | R1 (keluarkan dari inventaris), R3; identik |
| TC-F28 | `LedgerInInventory` melempar setelah ledger `Inventory` | R1, R2, R3; identik |
| TC-F29 | `EventBuffered` melempar | R1, R2, R3; identik; tanpa event |
| TC-F30 | `VerifyAgainst` Error atau melempar | Pembalikan best-effort **dan** `IntegrityFault = true`; tidak ada klaim sukses |
| TC-F31 | `CommitPoint` tercapai lalu probe melempar | Committed; event terkirim; `CommitSerial` +1 |
| TC-F32 | `RollbackStep1/2/3` melempar atau `RollbackVerify` tidak identik | `IntegrityFault = true`; tidak ada klaim sukses |

**Properti lintas kasus**

| ID | Properti | Hasil yang diharapkan |
|---|---|---|
| TC-F40 | Untuk setiap tahap pada TC-F02…F10 dan TC-F20…F29: perbandingan mendalam sebelum/sesudah | Identik, **atau** `IntegrityFault == true` (tidak ada kasus ketiga) |
| TC-F41 | Total jumlah `PartInstance` (semua kendaraan + inventaris) sebelum dan sesudah setiap kasus | Konstan (tidak ada part hilang atau terduplikasi) |
| TC-F42 | `PartLedger.VerifyAgainst` setelah setiap kasus rollback sukses | Tanpa Error; `InTransitCount` kembali seperti sebelumnya |
| TC-F43 | `SaveService` setelah kasus dengan `IntegrityFault` | Menolak menyimpan; berkas save tidak berubah |
| TC-F44 | `IVehicleAssembly` yang tidak mengimplementasikan `IAssemblyRevert` diberikan ke `PartTransferService` | `ArgumentException` sebelum mutasi apa pun (RV-4) |
| TC-F45 | `RevertInstall`/`RevertRemove` dengan prasyarat tidak terpenuhi | `InvalidOperationException` sebelum mutasi; tidak ada event |
| TC-F46 | Rollback tidak menaikkan `CommitSerial` dan tidak menandai `dirty` | Benar |

### 10.10 Exception safety transaksi dan event

Memakai fake `IEventBus` sebagai `inner` (dapat melempar di `Publish`), fake log, dan probe (§6.8.8). **Status: spesifikasi; belum diimplementasikan dan belum dijalankan.** Konvensi: "flag" = `IsTransactionActive`.

**Flag transaksi dan prioritas exception**

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-E01 | `events.Commit()` melempar setelah titik commit (inner melempar pada event pertama dari dua) | Flag `false` setelah kembali; hasil `Ok` dengan `EventsIncomplete = true`; state **tidak** di-rollback; `CommitSerial` +1; event kedua tetap dicoba; Error dilog |
| TC-E02 | `inner.Publish` melempar pada event kedua dari dua | Event pertama terkirim tepat sekali; event kedua hilang; `EventsIncomplete = true`; flag `false` |
| TC-E03 | Transaksi **berikutnya** setelah TC-E01/E02 | Hanya mengirim event miliknya; tidak ada sisa/ulang dari transaksi sebelumnya |
| TC-E04 | Exception asli di lapisan C **dan** `events.Rollback()` ikut melempar (fake) | Exception asli yang diteruskan; sekunder dilog; flag `false`; state identik (R4) atau `IntegrityFault` |
| TC-E05 | Exception asli di lapisan C **dan** `events.Commit()`/`Rollback()` melempar **serta** log melempar | Flag tetap `false` (lapisan A tidak memanggil apa pun yang dapat melempar) |
| TC-E06 | `BeginTransaction()` saat bus sudah buffering (milik pemilik lain) | `InvalidOperationException`; buffer lama utuh dan tidak terbuang; `PartTransferService` tidak mengubah state/ledger; flag direset ke `false` |
| TC-E07 | Panggilan `PartTransferService` kedua dari handler saat flush | `TransactionInProgress`; flag tetap `true` selama flush dan `false` setelah transaksi pertama selesai |
| TC-E08 | `ThrowOnHandlerException = true`, handler melempar saat flush | `Commit` melempar **setelah** semua event diproses (TE-10); hasil `Ok` dengan `EventsIncomplete = true`; flag `false`; state committed |
| TC-E09 | `events.IsBuffering` tetap `true` setelah pembersihan (disimulasikan, melanggar TE-9) | `IntegrityFault = true`; Error dilog; flag `false` |
| TC-E10 | Penahanan event melempar (kehabisan memori tersimulasi) di dalam transaksi | Diperlakukan sebagai kegagalan sebelum commit: R-seq, buffer dibuang, flag `false`; state identik atau `IntegrityFault` |

**Perilaku `TransactionalEventBus`**

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-E20 | `Commit()` mengirim snapshot; `inner.Publish` melempar di tengah | Semua event dicoba (TE-10); exception pertama dilempar setelah loop; `IsBuffering == false`; buffer kosong (TE-9) |
| TC-E21 | `Commit()` dipanggil dua kali berturut-turut | Pertama normal; kedua `InvalidOperationException` tanpa pengiriman ulang (TE-5, TE-11) |
| TC-E22 | `Commit()` gagal di tengah lalu `Commit()` dipanggil lagi | `InvalidOperationException`; event yang sudah terkirim tidak terkirim lagi; event yang gagal tidak dicoba lagi |
| TC-E23 | `Rollback()` setelah `Commit()` gagal | `InvalidOperationException`; tidak ada efek |
| TC-E24 | Handler mem-publish event baru saat flush | Dikirim langsung ke `inner` (TE-13), tidak masuk `pending`, tidak terkirim dua kali |
| TC-E25 | `Rollback()` dengan beberapa event tertahan | Tidak ada satu pun terkirim; `IsBuffering == false`; buffer kosong |
| TC-E26 | `Publish` saat tidak buffering | Langsung ke `inner` |
| TC-E27 | Kontrol: N event tertahan lalu `Commit()` normal | Tepat N pengiriman, urutan FIFO, tanpa duplikasi |
| TC-E28 | Kontrak pengiriman | Tidak ada tes yang mengasumsikan exactly-once; tes "event hilang" (TC-E01/E02) dan "tidak dikirim ulang" (TC-E03/E22) harus lulus bersamaan |

**`CommitSerial` dan dirty tracking**

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-E30 | `CommitSerial` untuk setiap transaksi committed | Naik tepat +1, termasuk saat flush gagal total |
| TC-E31 | `CommitSerial` pada rollback, `Rejected`, `PartNotInInventory`, `TransactionInProgress`, `IntegrityFault` | Tidak berubah |
| TC-E32 | Seluruh event hilang (flush gagal total) | `SaveService` tetap menyetel `dirty = true` dari perubahan `CommitSerial` |
| TC-E33 | Exception setelah titik commit (probe `CommitPoint`) | `CommitSerial` sudah +1 (penugasan dilakukan sebelum probe) |
| TC-E34 | Save selesai saat `CommitSerial == serialAtSnapshot` | `dirty` dihapus |
| TC-E35 | Commit baru terjadi antara snapshot dan verifikasi (disimulasikan) | `dirty` **tidak** dihapus (§7.2 langkah 7) |

### 10.11 Kegagalan logging (`SafeLog`) pada jalur exception-safety

Memakai fake `ILog` yang dapat melempar pada setiap panggilan (`Info`/`Warn`/`Error`), fake `inner` bus, dan probe (§6.8.8). **Status: spesifikasi; belum diimplementasikan dan belum dijalankan.**

| ID | Kasus | Hasil yang diharapkan |
|---|---|---|
| TC-L01 | **Flush dengan logger gagal:** tiga event tertahan; `inner.Publish` melempar pada event pertama **dan** `ILog.Error` ikut melempar | Event kedua dan ketiga **tetap dicoba dan terkirim**; exception pertama (dari `inner`, **bukan** dari logger) dilempar ulang setelah loop; `IsBuffering == false`; buffer kosong |
| TC-L02 | **Exception asli + rollback + logger gagal:** exception asli di lapisan C; `events.Rollback()` melempar; `ILog.Error` ikut melempar | Exception yang diteruskan adalah **exception asli** (tipe dan instance sama); tidak ada exception dari logger yang keluar; `IsTransactionActive == false`; state identik (R4) atau `IntegrityFault` |
| TC-L03 | **Logger gagal saat flush setelah commit:** transaksi committed; `inner.Publish` melempar untuk satu event dan `ILog.Error` ikut melempar | State tetap committed (tanpa rollback); `CommitSerial` +1 tepat sekali; hasil `Ok` dengan `EventsIncomplete = true`; event lain tetap dicoba; flag `false` |
| TC-L04 | `ILog.Info`/`Warn`/`Error` semuanya melempar pada transaksi normal (tanpa kegagalan) | Transaksi `Ok`; `EventsIncomplete == false`; tanpa exception; flag `false` |
| TC-L05 | Exception yang `Message`/`ToString()`-nya melempar dipakai sebagai exception handler | `SafeLog.Error(log, context, ex)` tidak melempar; loop (E-8/TE-10) berlanjut |
| TC-L06 | `inner` EventBus: satu handler melempar **dan** `ILog.Error` melempar | Handler berikutnya tetap dipanggil (E-8, LG-5) |
| TC-L07 | `DeferredQueue`: satu aksi melempar **dan** logger melempar | Aksi berikutnya tetap dijalankan (DQ-3) |
| TC-L08 | `MaxDispatchDepth` terlampaui **dan** logger melempar | Event dibuang; tanpa exception; dispatch lain tidak terganggu (E-9) |
| TC-L09 | `events.Commit()` gagal pada event pertama; logger melempar di setiap panggilan; ada tiga event | Tepat tiga percobaan `inner.Publish` (satu per event); tidak ada pengiriman ulang |
| TC-L10 | `events.Rollback()` dengan fake logger yang **mencatat panggilan** | Logger tidak dipanggil sama sekali (TE-14); `IsBuffering == false`; buffer kosong |
| TC-L11 | `Commit()` dengan logger gagal, kemudian transaksi berikutnya | Hanya event transaksi berikutnya yang terkirim; tidak ada sisa/ulang (TE-9, TE-11) |
| TC-L12 | `IsBuffering` tetap true setelah pembersihan (melanggar TE-9, disimulasikan) **dan** logger melempar | `IntegrityFault == true` (ditetapkan sebelum log); flag `false`; tanpa exception dari logger |
| TC-L13 | **Urutan state-dulu-log-kemudian (LG-3):** fake logger memeriksa status layanan saat dipanggil | Saat `SafeLog.Error` dipanggil, `EventsIncomplete`/`IntegrityFault` sudah bernilai final |
| TC-L14 | `ILog == null` diberikan ke komponen domain | `SafeLog` no-op; tanpa exception |
| TC-L15 | Logger melempar subclass `Exception` apa pun (termasuk jenis kehabisan memori tersimulasi) | Ditelan (LG-7); alur tidak berubah |
| TC-L16 | Pada setiap kasus TC-L01…L15 | `IsTransactionActive == false`, `IsBuffering == false`, buffer kosong, `CommitSerial` hanya bertambah untuk transaksi committed |
| TC-L17 | Tinjauan statis (daftar periksa review, bukan tes runtime): tidak ada pemanggilan `ILog` langsung di Core/Data/Vehicle | Semua pemanggilan lewat `SafeLog` (LG-2) |
