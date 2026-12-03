# TAMIMA · HPP Calculator (Umrah Land Arrangement)

Migrasi dan penyempurnaan **Kalkulator Umroh — Estimasi Biaya Land Arrangement**
(`01a23229-66a9-75e0-b317-c3bdc106734f`) menjadi aplikasi fullstack Next.js
(App Router) + PostgreSQL/Drizzle yang siap dideploy ke Vercel.

Aplikasi sumber direkonstruksi dari bundle produksinya (engine, master data, dan
workflow), bukan dibuat ulang dari nol. Seluruh rumus yang ditemukan
dipertahankan; lihat pemetaan di bawah.

---

## 1. Arsitektur

| Lapisan | Implementasi |
| --- | --- |
| UI | Next.js 16 App Router, React 19, Tailwind CSS v4, komponen client interaktif |
| Engine | `src/lib/engine.ts` — fungsi murni, tidak bergantung UI/DB |
| Master data | `src/lib/master.ts` (normalisasi & validasi) + `src/lib/defaults.ts` |
| Persistensi | PostgreSQL via Drizzle ORM (`src/db/schema.ts`) |
| API | `/api/health`, `/api/master`, `/api/hotels`, `/api/calculations` |
| Bootstrap | `src/db/bootstrap.ts` — `CREATE TABLE IF NOT EXISTS` + seed idempoten (aman untuk Vercel) |

### Tabel

- `master_profiles` — profil master (JSONB, bentuk data lama) + kurs, tier, opsional, city tour, profil perusahaan.
- `hotels` — katalog hotel Makkah/Madinah, tarif per tipe kamar, flag `is_sample`.
- `calculations` — arsip estimasi: snapshot form + hasil engine (JSONB) + total yang dihitung server.

---

## 2. Rumus yang dipertahankan (tidak diubah)

1. **Visa & handling** — jika ada `complexTiers` dengan `pax` sama persis:
   `visa = visaUSD × pax` (USD), `handling = (handlingSAR + opsSAR[durasi]) × pax`.
   Bila tidak ada: tier rentang pax (`visaTiers`/`handlingTiers`) → nilai default
   `visaFeeSAR`/`handlingFeeSAR`.
   Operasional memakai durasi total malam; bila durasi tidak tersedia dipakai durasi terdekat.
2. **Muthowif & tour leader** — `tarif SAR × jumlah hari` (biaya group, **bukan** per pax).
3. **Hotel** — `Σ (jumlah kamar[tipe] × tarif[tipe] × malam)` per kota, hanya untuk
   tipe dengan kamar dan tarif > 0.
4. **Alokasi kamar otomatis** — 4 konfigurasi (target 3,4 pax/kamar Makkah; 4 pax/kamar
   Madinah), optimasi over-capacity + deviasi share + batas Quint; fallback alokasi
   sekuensial. Fungsi: `buildAutoRoomOptions`, `resolveAutoRooms`, `nearestAllocation`.
5. **Tiket maskapai & ujroh** — `harga IDR × pax`, dikonversi ke SAR/USD dengan kurs master.
6. **Opsional / city tour / custom item** — harga × pax; item terpilih masuk **grand total**,
   item tidak terpilih dibawa sebagai **excluded items**.
7. **Total** — `baseTotal` = visa + handling + hotel + muthowif + tour leader + tiket + ujroh;
   `grandTotal` = base + item opsional; `per pax` = total / pax (pembulatan IDR 0 desimal,
   SAR/USD 2 desimal). Konversi SAR→IDR, SAR→USD memakai kurs master.
8. **Periode** — tanggal berangkat + total malam.

Semua default master (kurs 4.906 / 16.400, visa 535 SAR, handling 50 SAR, muthowif 300 SAR,
tour leader 250 SAR, 8 item opsional, 12 city tour, konfigurasi kamar) berasal dari aplikasi sumber.

---

## 3. Perubahan dari aplikasi sumber

- **Data & arsip**: localStorage (`umroh_saved`) → PostgreSQL. Tersedia tombol
  *Impor arsip lama* di tab Riwayat yang membaca `umroh_saved` dan menyimpannya ke DB
  dengan bentuk snapshot yang sama (backward compatible).
- **Total dihitung ulang di server** saat penyimpanan (`POST /api/calculations`) agar
  angka yang diarsipkan tidak dapat dimanipulasi dari client.
- **Master data & katalog hotel** kini persisten, dapat diedit, dan diimpor
  (CSV dengan alias kolom template lama: `Hotel`, `Kota`, `Rate Single`, …).
- **Katalog contoh**: 5 hotel dari template Excel sumber disimpan dengan flag
  `is_sample` dan diberi badge **Contoh** di UI. Bukan data produksi; dapat dihapus/diganti.
- **UI/UX** didesain ulang (identitas TAMIMA, navigasi 4 tab, panel estimasi sticky,
  ringkasan komposisi biaya, peringatan kapasitas/tarif, laporan cetak A4 dengan print CSS).
- **Resiliensi**: halaman tetap merender kalkulator jika database bermasalah, dengan banner
  peringatan; API mengembalikan pesan validasi yang jelas.
- **Vercel**: tidak ada penulisan filesystem; schema dibuat idempoten oleh bootstrap.

Tidak ada business logic baru yang diciptakan: tier, tarif, dan formula tetap seperti sumber.

---

## 4. Struktur berkas utama

```
src/app/page.tsx                 # server entry (dynamic, load AppData)
src/app/api/...                  # health, master, hotels, calculations
src/components/app-shell.tsx     # navigasi + header + branding
src/components/calculator-app.tsx# state orchestrator (tab, master, hotel, riwayat, laporan)
src/components/calculator-form.tsx
src/components/result-panel.tsx
src/components/report-sheet.tsx  # laporan cetak / PDF (window.print)
src/components/master-editor.tsx
src/components/hotel-catalog.tsx
src/components/history-view.tsx
src/lib/engine.ts                # engine perhitungan (port 1:1)
src/lib/defaults.ts              # master data & konfigurasi kamar sumber
src/lib/master.ts                # normalisasi master (backward compatible)
src/lib/data.ts                  # query/mutasi server
src/db/schema.ts, bootstrap.ts
```

---

## 5. Menjalankan & deploy

```bash
npm install
# .env
DATABASE_URL=postgresql://user:pass@host:5432/db
npx drizzle-kit push   # opsional: bootstrap juga membuat tabel otomatis
npm run build && npm start
```

Vercel: set `DATABASE_URL` (Postgres) pada Environment Variables, deploy. Health check:
`GET /api/health` → `{ status: "ok", database: "connected" }`.

---

## 6. Status fase & QA

| Fase | Lingkup | Status |
| --- | --- | --- |
| 1 | Fondasi migrasi, engine & UI kalkulator | ✅ selesai |
| 2 | Master data, katalog hotel, persistensi | ✅ selesai |
| 3 | Arsip estimasi, laporan cetak, impor data lama | ✅ selesai |
| 4 | (usulan) Auth/multi-workspace, impor Excel, PDF server-side | ⏸ menunggu persetujuan |

Bukti uji: `next typegen`, `tsc --noEmit`, `next build`, health check, serta uji API
end-to-end (perhitungan hotel/visa/muthowif/tiket/opsional, prioritas tier kompleks,
simpan–buka–hapus arsip, CRUD hotel, PUT master) semuanya lulus.

**Sisa defect / batasan yang diketahui**

- Impor katalog hotel baru mendukung CSV/teks (belum XLSX/Excel di browser).
- Belum ada autentikasi/otorisasi; satu workspace default (`slug = default`).
- Laporan memakai `window.print()` (PDF via dialog browser), belum PDF server-side.
- Master data belum memiliki impor/ekspor Excel seperti aplikasi sumber.

---

## 7. Persistensi enterprise (Fase 6)

**Database:** PostgreSQL terkelola melalui `DATABASE_URL` (Vercel Postgres / Neon / Supabase — Postgres standar, tanpa SDK vendor). Dipilih karena aplikasi sudah memakai `pg` + Drizzle; tidak ada perpindahan engine.

**Skema:** `companies`, `users`, `master_profiles` + `master_data_versions`, `hotels`, `calculations` (head) + `calculation_snapshots` (riwayat append-only), `calculation_drafts` (autosave server), `document_exports` + `document_counters`, `audit_logs`. Migrasi skema bersifat aditif & idempoten (`src/db/bootstrap.ts`) dan berjalan otomatis saat server pertama kali menyala.

**Perilaku:**
- Simpan = versi baru; setiap perubahan menambah snapshot permanen. Pembaruan memakai `expectedVersion` (konflik antar-perangkat → HTTP 409, tidak pernah menimpa diam-diam).
- Hapus = pindah ke Sampah (soft delete); hapus permanen hanya dari Sampah.
- Autosave draf ke server per operator/perangkat; draf mengikuti operator ke perangkat lain.
- Migrasi `umroh_saved` (localStorage) → `POST /api/migrate`: tanpa batas 50, idempoten (`uid = legacy:<id>`), tanggal asli dipertahankan, total lama dicatat & dibandingkan.
- Backup JSON ber-checksum (`GET /api/backup`) dan restore gabung (`POST /api/backup`).

**Keamanan:** `DATABASE_URL` hanya dibaca modul `server-only`; tidak ada variabel `NEXT_PUBLIC_*`. Setel `ADMIN_API_TOKEN` agar backup/restore/hapus permanen memerlukan token. **Belum ada autentikasi**: profil operator adalah identitas yang dinyatakan pengguna (atribusi), dan endpoint API lain masih terbuka.
