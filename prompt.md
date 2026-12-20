# Singapore Jobs — Gemini Canvas Application Prompt v2.0

> **Tujuan:** Instruksi implementasi untuk membangun aplikasi katalog lowongan kerja Singapore yang berfungsi langsung di Gemini Canvas. Dokumen ini adalah spesifikasi produk dan implementasi, bukan permintaan membuat mockup.

## 1. Peran dan hasil akhir

Bertindak sebagai Product Designer, UI/UX Designer, dan Senior Frontend Engineer.

Bangun aplikasi **Singapore Jobs** dengan dua halaman utama:
- **MainPage:** katalog lowongan kerja dengan pencarian, filter, pengurutan, dan grid dua kolom pada mobile.
- **JobDetailPage:** detail lengkap satu lowongan berdasarkan ID.

Aplikasi harus interaktif, responsif, mudah digunakan, dan mengambil data aktual dari GitHub. Jangan berhenti pada wireframe, screenshot, atau desain statis.

## 2. Aturan kerja khusus Gemini Canvas

Sebelum menulis kode:
1. Periksa kemampuan dan runtime yang benar-benar tersedia di Gemini Canvas saat ini.
2. Tentukan pendekatan implementasi yang paling kompatibel dengan runtime tersebut.
3. Gunakan React/TypeScript atau library lain hanya jika didukung dan dapat dijalankan di Canvas.
4. Jangan memaksakan React Router, Tailwind, struktur folder, package manager, atau dependency yang tidak tersedia.
5. Jika runtime menyediakan mekanisme routing, state, styling, atau preview sendiri, gunakan mekanisme tersebut secara konsisten.
6. Jangan mengklaim fitur atau pengujian berhasil jika belum benar-benar dijalankan.

Prioritaskan hasil yang dapat langsung dijalankan dan diedit di Gemini Canvas. Jika ada keterbatasan runtime, jelaskan secara spesifik dan implementasikan alternatif kompatibel terbaik tanpa mengganti tujuan produk.

## 3. Sumber data — satu-satunya source of truth

Gunakan GitHub RAW JSON berikut:

```javascript
const JOBS_API =
  "https://raw.githubusercontent.com/alfazarqom/phissing-whatsapp/refs/heads/main/jobs.json";
```

Repository:
https://github.com/alfazarqom/phissing-whatsapp/blob/main/jobs.json

Ketentuan:
- Ambil data menggunakan Fetch API atau mekanisme HTTP yang kompatibel dengan Canvas.
- Ambil seluruh record; jangan membatasi jumlah pekerjaan.
- Jangan membuat, menambahkan, atau mencampur dummy jobs.
- Jangan hardcode isi lowongan ke dalam UI.
- Gunakan `id` sebagai identifier unik.
- Semua halaman dan komponen membaca dari satu data store/state hasil fetch yang sama.
- Sediakan refresh manual untuk mengambil data terbaru.
- Tampilkan waktu pembaruan terakhir hanya jika benar-benar tersedia dari proses fetch; jangan mengarang timestamp sumber.
- Tangani kegagalan jaringan, HTTP non-2xx, JSON invalid, dan kemungkinan pembatasan CORS. Jangan mengakali CORS dengan proxy yang tidak disetujui atau tidak tersedia.
- Jangan mengubah atau mengirim data ke repository; aplikasi hanya membaca JSON publik.

## 4. Audit schema dan validasi data

Sebelum implementasi UI, baca JSON aktual dari URL sumber. Validasi struktur dan tipe data berdasarkan respons aktual, bukan hanya contoh di dokumen ini.

Struktur top-level yang telah ditemukan saat penyusunan prompt ini:

```text
Job
├── id
├── title
├── company
├── category
├── icon
├── location
│   ├── country
│   ├── region
│   ├── area
│   ├── address
│   ├── postal_code
│   └── coordinates
│       ├── latitude
│       ├── longitude
│       ├── precision
│       ├── source
│       └── verified (optional; tidak selalu tersedia)
├── salary
│   ├── min
│   ├── max
│   ├── currency
│   ├── period
│   └── negotiable
├── employment
│   ├── type
│   ├── experience_level
│   ├── experience_required
│   ├── education_required
│   ├── requirements_source
│   └── requirements_confidence
├── description
├── full_description
├── responsibilities[]
├── qualifications[]
├── skills[]
└── work_authorization
    ├── work_permit
    ├── s_pass
    ├── employment_pass
    ├── visa_sponsorship
    └── eligible_nationalities[]
```

Aturan validasi:
- Perlakukan field nullable, optional, dan nested object yang mungkin hilang secara aman.
- Validasi bahwa respons utama berupa array.
- Validasi setiap record sebelum digunakan.
- Tolak atau tandai record yang tidak memiliki `id` atau `title` yang valid; jangan membuat ID pengganti yang seolah-olah berasal dari sumber.
- Deteksi duplicate ID dan cegah navigasi ambigu.
- Pertahankan nilai asli dari API; normalisasi hanya untuk kebutuhan tampilan/pencarian.
- Jangan mengubah `false` menjadi `null`, atau `null` menjadi `false`.
- Jangan menampilkan string `null`, `undefined`, `NaN`, atau `[object Object]`.
- Jika field kosong atau tidak tersedia, sembunyikan nilai tersebut atau tampilkan label netral seperti "Not provided" sesuai konteks.
- Jangan mengasumsikan semua field yang ada pada contoh schema selalu tersedia di setiap record.
- Jangan mengasumsikan daftar enum tertutup; tampilkan nilai baru dari API dengan fallback yang aman.

## 5. Arsitektur aplikasi dan state

Pisahkan tanggung jawab secara logis, menyesuaikan kemampuan Canvas:
- **Jobs service:** fetch, HTTP error handling, parsing, dan validasi.
- **Jobs state/store:** satu sumber state untuk daftar pekerjaan, loading, error, dan waktu refresh.
- **Selectors/helpers:** pencarian, filter, sorting, format salary, dan format lokasi.
- **Shared components:** header, search, filter, card, badge, loading, empty, dan error states.
- **Pages:** MainPage dan JobDetailPage.

Jangan melakukan fetch ulang untuk setiap kartu atau setiap komponen. Satu kali fetch harus menyediakan data untuk katalog dan detail. Refresh harus memperbarui data tanpa membuat state duplikat yang tidak konsisten.

Jika runtime mendukung routing URL, gunakan pola:
- `/` → MainPage
- `/job/:id` → JobDetailPage

Jika runtime Canvas tidak mendukung routing URL, implementasikan navigasi internal yang stabil dan tetap menyediakan tombol kembali. Jangan berpura-pura bahwa URL routing tersedia jika tidak.

## 6. MainPage — katalog lowongan

### 6.1 Header
Tampilkan:
- Brand/title: **Singapore Jobs**
- Heading: **Find Your Next Job**
- Subtitle: **Explore Career Opportunities in Singapore**
- Total jumlah lowongan yang berhasil divalidasi.
- Search bar.
- Tombol refresh data.

### 6.2 Search
Pencarian realtime, case-insensitive, dan trim whitespace. Cari pada field:
- `id`
- `title`
- `company`
- `category`
- `location.area`
- `location.region`
- `location.country`
- `location.address` jika tersedia

Search harus dikombinasikan dengan category filter dan sorting. Jangan mengubah data sumber saat pencarian.

### 6.3 Category filter
- Buat daftar kategori secara dinamis dari data yang berhasil divalidasi.
- Sediakan **All Jobs** sebagai pilihan default.
- Jangan hardcode daftar kategori.
- Gunakan horizontal scrolling pada layar sempit.
- Tampilkan jumlah hasil sesuai kategori jika tidak membuat UI terlalu padat.
- Pastikan kombinasi search dan filter bekerja dengan benar.

### 6.4 Sorting
Sediakan pilihan:
- Recommended / Default (urutan asli API).
- Salary: highest first.
- Salary: lowest first.
- Job title: A–Z.
- Company: A–Z.

Aturan salary sorting:
- Bandingkan hanya nilai salary yang valid dan menggunakan currency serta period yang sebanding.
- Jangan membandingkan angka antar-currency atau antar-period secara langsung.
- Record dengan salary yang tidak lengkap ditempatkan setelah record yang dapat dibandingkan.
- Jangan mengonversi currency atau period tanpa sumber kurs/konversi yang sah.

### 6.5 Job counter dan result state
Tampilkan jumlah hasil saat ini dan total data yang tersedia. Bedakan:
- Belum ada data karena loading.
- Tidak ada lowongan pada sumber.
- Tidak ada hasil untuk kata pencarian/filter.
- Gagal memuat data.

### 6.6 Job grid
Grid wajib dua kolom pada mobile:

```css
.job-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}
```

Responsive:
- Mobile: 2 kolom, tanpa pengecualian pada ukuran mobile normal.
- Tablet: 2–3 kolom sesuai ruang.
- Desktop: 3–4 kolom sesuai lebar konten.

Gunakan `minmax(0, 1fr)`, `min-width: 0`, dan wrapping yang tepat agar teks panjang tidak menyebabkan overflow.

### 6.7 Job card
Tampilkan:
- Icon dari field `icon`.
- `title`
- `company`
- `category`
- `location.area` dan country jika relevan.
- Salary min–max, currency, dan period jika nilainya valid.
- `employment.type`
- `id`

Desain:
- Surface putih.
- Radius sekitar 16px.
- Border tipis dan shadow halus.
- Judul maksimal 2–3 baris dengan wrapping yang baik.
- Nama perusahaan maksimal 2 baris.
- Salary mudah ditemukan.
- Category badge ringkas.
- Area klik seluruh card.
- Hover, focus, dan pressed states.
- Touch target minimal 44px untuk kontrol interaktif.

Jangan membuat tombol Apply atau link lamaran karena schema saat ini tidak menyediakan application URL.

## 7. JobDetailPage — detail pekerjaan

Ambil record berdasarkan ID yang dipilih. Pastikan detail yang dibuka selalu cocok dengan ID tersebut.

Urutan konten yang disarankan:

### 7.1 Job header
- Back button.
- Job icon.
- Job title.
- Company.
- Category.
- Job ID.
- Location area/country.
- Employment type.

### 7.2 Salary
- Minimum salary.
- Maximum salary.
- Currency.
- Period.
- Negotiable hanya jika nilainya bukan null dan valid.

Format sesuai data, misalnya `SGD 1,800 – 2,500 / month` atau `/ year`. Jangan mengubah yearly menjadi monthly atau sebaliknya. Jika hanya satu batas gaji tersedia, tampilkan dengan label yang jelas.

### 7.3 Employment information
Tampilkan:
- Employment type.
- Experience level.
- Experience required.
- Education required.

**Penting:** jika `requirements_source` menunjukkan bahwa persyaratan diinferensikan dari job title/role, tampilkan disclaimer yang jelas, misalnya:
"Experience and education details are estimates, not confirmed employer requirements."

Gunakan `requirements_confidence` sebagai metadata kualitas informasi, bukan sebagai bukti bahwa employer telah mengonfirmasi persyaratan.

### 7.4 Description
Tampilkan `description` dan `full_description` jika tersedia. Hindari pengulangan yang tidak perlu; gunakan ringkasan dan bagian detail dengan hierarki yang jelas.

### 7.5 Responsibilities, qualifications, dan skills
- Render semua item `responsibilities[]` sebagai list.
- Render semua item `qualifications[]` sebagai list.
- Render semua item `skills[]` sebagai chips atau list ringkas.
- Jika array kosong, sembunyikan section atau tampilkan empty message yang sesuai.
- Jangan membuat item tambahan.

### 7.6 Work authorization
Tampilkan:
- `work_permit`
- `s_pass`
- `employment_pass`
- `visa_sponsorship`
- `eligible_nationalities[]`

Aturan:
- Boolean true dan false ditampilkan secara eksplisit sebagai status dari data sumber, bukan jaminan keputusan imigrasi.
- Null/missing ditampilkan sebagai "Not specified", bukan false.
- Tampilkan seluruh eligible nationalities yang tersedia.
- Jangan memperluas atau menyimpulkan nationality yang tidak tercantum.
- Tambahkan disclaimer: "Work pass eligibility and sponsorship details must be confirmed with the employer and the relevant Singapore authorities. This listing is not an immigration approval."

### 7.7 Location
Tampilkan jika tersedia:
- Country.
- Region.
- Area.
- Address.
- Postal code.
- Latitude dan longitude.
- Coordinate precision.
- Coordinate source bila berguna.

Aturan koordinat:
- Periksa latitude dan longitude sama-sama valid sebelum menampilkan tombol Maps.
- Bedakan precision `area`, `building`, dan `terminal`.
- Jangan menyebut koordinat area sebagai alamat gedung atau titik lokasi kerja yang terverifikasi.
- Field `verified` bersifat optional; jangan mengasumsikan nilainya.
- Jika koordinat tidak ada atau tidak valid, jangan tampilkan tombol Maps.
- Buka Google Maps menggunakan koordinat aktual dari record, bukan alamat atau koordinat buatan.

## 8. Navigation dan state preservation

- Job card membuka detail record dengan ID yang sama.
- Back button mengembalikan pengguna ke katalog.
- Browser Back dan Forward harus bekerja jika URL routing didukung.
- Saat kembali dari detail, pertahankan query search, selected category, sorting, dan posisi scroll jika runtime memungkinkan.
- ID tidak ditemukan harus menampilkan halaman "Job not found" dengan tombol kembali.
- Refresh data tidak boleh membuat detail salah mengarah ke record lain.
- Jangan membuat route atau tombol yang tidak memiliki aksi.

## 9. iOS-inspired Design System

Buat tampilan premium, minimal, rapi, dan konsisten. Gunakan iOS sebagai inspirasi visual, bukan meniru aset atau branding Apple.

### Color tokens

| Token | Value |
|---|---|
| Background | #F5F5F7 |
| Surface | #FFFFFF |
| Primary | #007AFF |
| Primary Text | #1D1D1F |
| Secondary Text | #86868B |
| Border | #E5E5EA |
| Success | #34C759 |
| Warning | #FF9500 |
| Error | #FF3B30 |

### Typography
Gunakan system font stack yang tersedia:
```css
font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display",
  "SF Pro Text", sans-serif;
```

Jangan mengasumsikan SF Pro tersedia pada semua perangkat. Sediakan fallback system sans-serif.

### Component tokens
- Job card: radius sekitar 16px.
- Search input: radius sekitar 14px.
- Button: radius sekitar 12px.
- Category chip dan badge: pill.
- Detail section: surface dengan radius sekitar 16px.
- Modal/filter picker: BottomSheet-style jika interaksi modal diperlukan dan didukung runtime.
- Spacing, typography scale, border, elevation, dan control heights harus konsisten.

### Interaction
- Touch target minimal 44×44px.
- Focus state terlihat dan dapat digunakan dengan keyboard.
- Pressed state pada card/button.
- Transisi singkat dan tidak berlebihan.
- Hormati reduced-motion preference jika runtime mendukung.
- Jangan memakai native select yang tidak konsisten dengan design system; gunakan custom picker atau BottomSheet jika tersedia.

## 10. Responsive layout dan scrolling

Dukung iPhone, Android, iPad, tablet, laptop, dan desktop.

Mobile:
- Grid tetap 2 kolom.
- Search full width.
- Category chips horizontal scroll.
- Card ringkas tetapi tetap terbaca.
- Detail satu kolom.
- Back button mudah dijangkau.
- Safe area diperhitungkan.
- Tidak ada horizontal overflow.

Gunakan layout root yang fleksibel:
```css
.app {
  min-height: 100%;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
  min-height: 0;
}
```

Jangan mengunci tinggi halaman dengan fixed/absolute positioning yang membuat konten tertutup. Pastikan area scroll berada pada container yang tepat dan halaman detail dapat discroll penuh.

## 11. Loading, error, empty, dan refresh states

Implementasikan:
- Initial loading skeleton.
- Fetch error state dengan pesan yang mudah dipahami.
- Retry button.
- Manual refresh.
- Empty source state.
- Empty search/filter state.
- Invalid job ID state.
- Invalid JSON state.
- Partial/missing field handling.
- Duplicate ID handling.
- Network failure dan HTTP error handling.

Jangan menampilkan dummy data saat loading atau error. Jangan menyamarkan error fetch sebagai katalog kosong. Saat refresh gagal, pertahankan data valid sebelumnya jika tersedia dan beri tahu pengguna bahwa pembaruan gagal.

## 12. Performance, accessibility, dan kualitas

- Hindari fetch berulang untuk komponen yang sama.
- Hindari rendering ulang seluruh aplikasi yang tidak diperlukan.
- Gunakan stable key berdasarkan job ID.
- Gunakan semantic buttons, headings, lists, dan labels.
- Pastikan kontras teks memadai.
- Semua kontrol dapat diakses dengan keyboard bila platform mendukung.
- Beri accessible label pada icon-only buttons.
- Jangan memakai emoji sebagai pengganti icon sistem.
- Gunakan Lucide React jika tersedia; jika tidak, gunakan icon set yang kompatibel atau fallback visual konsisten.
- Jangan membuat dependency baru tanpa kebutuhan dan dukungan runtime.

## 13. Data integrity dan batasan produk

- GitHub JSON adalah satu-satunya sumber fakta lowongan.
- Jangan membuat nama perusahaan, salary, alamat, koordinat, persyaratan, visa status, atau nationality.
- Jangan menyajikan inferred requirements sebagai fakta yang dikonfirmasi employer.
- Jangan menyatakan lowongan masih aktif/tersedia karena schema tidak menyediakan status verifikasi lowongan yang dapat diandalkan.
- Jangan menambahkan tombol Apply tanpa application URL yang sah.
- Jangan menambahkan login, pembayaran, backend, database, atau admin panel; semua itu di luar scope aplikasi katalog ini.
- Jangan mengubah file atau data GitHub dari aplikasi.

## 14. Testing dan acceptance criteria

Setelah implementasi, jalankan pengujian yang benar-benar dapat dilakukan di Gemini Canvas. Jika suatu pengujian tidak dapat dijalankan, tandai sebagai belum diverifikasi dan jelaskan alasannya.

### Data
- [ ] URL RAW dapat di-fetch.
- [ ] JSON berhasil diparse dan divalidasi.
- [ ] Semua record valid ditampilkan.
- [ ] ID unik digunakan sebagai key.
- [ ] Null dan optional fields tidak merusak UI.
- [ ] Tidak ada dummy jobs.
- [ ] Data refresh memperbarui katalog.

### MainPage
- [ ] Grid 2 kolom pada mobile.
- [ ] Search realtime dan case-insensitive.
- [ ] Search dapat dikombinasikan dengan category filter.
- [ ] Category dibuat dari data aktual.
- [ ] Sorting berfungsi dan tidak membandingkan salary lintas currency/period.
- [ ] Counter sesuai hasil filter.
- [ ] Empty state berbeda dari error state.

### JobDetailPage
- [ ] Setiap card membuka ID yang benar.
- [ ] Seluruh field yang tersedia ditampilkan.
- [ ] Salary monthly/yearly diformat benar.
- [ ] Responsibilities, qualifications, dan skills dirender lengkap.
- [ ] Inferred requirements diberi disclaimer.
- [ ] Work authorization tidak mengubah null menjadi false.
- [ ] Maps hanya tersedia untuk koordinat valid.

### Navigation dan responsive
- [ ] Back button berfungsi.
- [ ] Browser Back/Forward diuji jika didukung.
- [ ] Search/filter state dipertahankan ketika kembali jika memungkinkan.
- [ ] Mobile, tablet, dan desktop diperiksa.
- [ ] Tidak ada horizontal overflow.
- [ ] Touch targets dan focus states diperiksa.

### Reliability
- [ ] Loading skeleton.
- [ ] Retry setelah error.
- [ ] Invalid JSON ditangani.
- [ ] Invalid job ID ditangani.
- [ ] Refresh gagal tidak menghapus data valid sebelumnya.

## 15. Urutan eksekusi

Laksanakan secara berurutan:
1. Periksa runtime dan kemampuan Gemini Canvas.
2. Fetch dan audit JSON aktual dari GitHub.
3. Validasi schema dan tipe data.
4. Implementasikan data service dan state tunggal.
5. Implementasikan design tokens dan shared components.
6. Implementasikan MainPage.
7. Implementasikan search, dynamic category filter, sorting, dan counter.
8. Implementasikan JobDetailPage.
9. Implementasikan navigation dan state preservation.
10. Implementasikan loading, error, empty, dan refresh states.
11. Periksa responsive layout dan accessibility.
12. Jalankan acceptance tests yang tersedia.
13. Laporkan hasil implementasi dan pengujian secara jujur.

## 16. Instruksi akhir

**Mulai bangun aplikasi Singapore Jobs sekarang di Gemini Canvas.**

Hasil akhir harus berupa aplikasi yang berjalan dan dapat digunakan, bukan hanya rencana atau desain statis. Utamakan kompatibilitas runtime Canvas, integritas data GitHub, pengalaman mobile-first, dan konsistensi iOS-inspired UI.

Jangan mengarang fitur yang tidak didukung. Jangan mengklaim pengujian berhasil tanpa menjalankannya. Jika ada keterbatasan teknis, jelaskan secara spesifik dan tetap selesaikan bagian yang dapat diimplementasikan.
