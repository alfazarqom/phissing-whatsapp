# Singapore Jobs — Gemini Canvas Application

## 1. Role & Objective

Bertindak sebagai Senior AI Prompt Engineer, UI/UX Designer, Product Designer, dan Senior Frontend Engineer.

Bangun aplikasi web **Singapore Jobs**, sebuah platform katalog lowongan kerja Singapore yang mengambil data secara langsung dari GitHub JSON.

Aplikasi harus:
- Menggunakan data lowongan aktual.
- Memiliki MainPage dan JobDetailPage.
- Menggunakan katalog Grid 2 kolom.
- Mengadopsi responsive iOS UI Kit.
- Mobile-first dan mudah digunakan.
- Berfungsi sebagai aplikasi interaktif, bukan sekadar mockup.

## 2. Data Source

Gunakan GitHub RAW JSON sebagai satu-satunya sumber data:

```javascript
const JOBS_API =
  "https://raw.githubusercontent.com/alfazarqom/phissing-whatsapp/refs/heads/main/jobs.json";
```

Repository:
https://github.com/alfazarqom/phissing-whatsapp/blob/main/jobs.json

Ketentuan:
1. Gunakan Fetch API.
2. Ambil seluruh data JSON.
3. Jangan membatasi jumlah lowongan.
4. Jangan membuat dummy data.
5. Jangan hardcode data pekerjaan.
6. Gunakan `id` sebagai unique identifier.
7. Pertahankan struktur JSON asli.
8. Handle loading, error, empty state, dan retry.
9. Handle null dan optional fields.
10. Data harus dapat diperbarui ketika GitHub JSON berubah.

Sebelum implementasi, audit struktur JSON aktual dan sesuaikan TypeScript interface dengan field yang benar-benar tersedia.

## 3. Application Pages

Aplikasi memiliki dua halaman utama.

### MainPage

Berfungsi sebagai katalog seluruh lowongan kerja.

Komponen:
- Header
- SearchBar
- CategoryFilter
- JobCounter
- JobGrid
- JobCard

### JobDetailPage

Berfungsi menampilkan detail lowongan berdasarkan ID.

Komponen:
- BackButton
- JobHeader
- CompanyInformation
- SalaryInformation
- EmploymentInformation
- JobDescription
- Responsibilities
- Qualifications
- Skills
- WorkAuthorization
- LocationInformation

### Navigation

Gunakan routing berbasis job ID.

Contoh:

```text
/         → MainPage
/job/SG001 → JobDetailPage
/job/SG002 → JobDetailPage
```

Pastikan browser Back dan Forward berfungsi.

## 4. MainPage — Job Catalog

### Header

Tampilkan:
- Logo Singapore Jobs.
- Heading: Find Your Next Job.
- Subtitle: Explore Career Opportunities in Singapore.
- Total jumlah lowongan.
- Search bar.
- Filter kategori.

### Search

Implementasikan realtime search berdasarkan:
- `id`
- `title`
- `company`
- `category`
- `location.area`
- `location.country`

Search harus dapat dikombinasikan dengan category filter.

### Category Filter

Buat kategori secara dinamis dari JSON.

Ketentuan:
- All Jobs sebagai default.
- Tidak menggunakan kategori hardcoded.
- Horizontal scrolling pada mobile.
- Filter realtime.

### Job Grid

WAJIB menggunakan Grid 2 kolom pada mobile.

```css
.job-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}
```

Responsive:

| Device | Grid |
|---|---|
| Mobile | 2 kolom |
| Tablet | 2–3 kolom |
| Desktop | 3–4 kolom |

### Job Card

Setiap kartu menampilkan:
- `icon`
- `title`
- `company`
- `category`
- `location.area`
- `salary.min`
- `salary.max`
- `salary.currency`
- `salary.period`
- `employment.type`
- `id`

Desain:
- White background.
- Border radius 16px.
- Subtle border.
- Soft shadow.
- Lucide icons.
- Job title maksimal 2–3 baris.
- Company name maksimal 2 baris.
- Salary terlihat jelas.
- Category badge.
- Touch-friendly.
- Hover dan pressed state.

Seluruh kartu dapat diklik dan membuka JobDetailPage berdasarkan ID yang benar.

## 5. JobDetailPage

Tampilkan informasi lengkap berdasarkan data JSON aktual.

### Job Header
- Job icon.
- Job title.
- Company.
- Category.
- Job ID.
- Location.
- Employment type.

### Salary Information
- Minimum salary.
- Maximum salary.
- Currency.
- Salary period.
- Negotiable status.

Contoh: `SGD 1,800 – 2,500 / month`

Jangan membuat nilai gaji yang tidak tersedia.

### Employment Information
- Employment type.
- Experience level.
- Experience required.
- Education required.

### Job Description

Tampilkan:
- `description`
- `full_description`

### Responsibilities

Render seluruh array `responsibilities` menggunakan list.

### Qualifications

Render seluruh array `qualifications` menggunakan list.

### Skills

Render seluruh array `skills` menggunakan skill chips.

### Work Authorization

Tampilkan:
- `work_permit`
- `s_pass`
- `employment_pass`
- `visa_sponsorship`
- `eligible_nationalities`

Gunakan badge:
- true = Available.
- false = Not Available.

Jangan menyimpulkan ketersediaan visa sponsorship atau izin kerja berdasarkan asumsi.

### Location Information

Tampilkan:
- Country.
- Region.
- Area.
- Address.
- Postal code.
- Latitude.
- Longitude.

Jika koordinat tersedia, sediakan tombol Open in Maps.

Jangan membuat alamat atau koordinat palsu.

## 6. iOS UI Design System

Gunakan iOS-inspired UI Kit dengan tampilan premium, modern, dan minimalis.

### Color Palette

| Token | Color |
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

```css
font-family:
  -apple-system,
  BlinkMacSystemFont,
  "SF Pro Display",
  "SF Pro Text",
  sans-serif;
```

### Component Style

| Component | Style |
|---|---|
| Job Card | Rounded 16px |
| Search Input | Rounded 14px |
| Button | Rounded 12px |
| Category Chip | Pill |
| Badge | Pill |
| Detail Section | Rounded 16px |
| Modal | iOS Bottom Sheet |

### Design Principles

- Mobile-first.
- Clean and minimal.
- Consistent spacing.
- Native iOS-inspired interaction.
- Subtle transitions.
- Smooth scrolling.
- Touch-friendly controls.
- Avoid excessive gradients.
- Avoid unnecessary animations.
- No cluttered layouts.

## 7. Responsive Layout

Pastikan aplikasi mendukung:
- iPhone.
- Android.
- iPad.
- Tablet.
- Laptop.
- Desktop.

Mobile requirements:
1. Grid tetap 2 kolom.
2. Search bar full width.
3. Category filter horizontal scrolling.
4. Job cards compact dan mudah dibaca.
5. Detail page satu kolom.
6. Back button mudah dijangkau.
7. Mendukung iOS safe area.
8. Tidak ada horizontal overflow.
9. Touch target minimal 44px.
10. Gunakan flexible layout.

Root layout:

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

## 8. Technical Architecture

Gunakan:
- React.
- TypeScript.
- Tailwind CSS.
- Lucide React.
- React Router.
- Fetch API.

Struktur project:

```text
src/
├── components/
│   ├── Header.tsx
│   ├── SearchBar.tsx
│   ├── CategoryFilter.tsx
│   ├── JobCard.tsx
│   ├── JobGrid.tsx
│   ├── SalaryDisplay.tsx
│   ├── StatusBadge.tsx
│   └── LoadingState.tsx
│
├── pages/
│   ├── MainPage.tsx
│   └── JobDetailPage.tsx
│
├── services/
│   └── jobsService.ts
│
├── hooks/
│   └── useJobs.ts
│
├── types/
│   └── job.ts
│
├── App.tsx
└── main.tsx
```

Sesuaikan struktur dengan runtime Gemini Canvas jika diperlukan.

## 9. Data Model

Gunakan TypeScript interface berdasarkan hasil audit JSON aktual. Jangan menganggap semua field selalu tersedia.

Contoh field utama:

```typescript
interface Job {
  id: string;
  title: string;
  company: string;
  category: string;
  icon: string;

  location: {
    country: string;
    region: string | null;
    area: string;
    address: string | null;
    postal_code: string | null;
    coordinates: {
      latitude: number | null;
      longitude: number | null;
      precision: string | null;
      source: string | null;
    };
  };

  salary: {
    min: number | null;
    max: number | null;
    currency: string;
    period: string;
    negotiable: boolean | null;
  };

  employment: {
    type: string;
    experience_level: string;
    experience_required: string;
    education_required: string;
    requirements_source: string;
    requirements_confidence: string;
  };

  description: string;
  full_description: string;
  responsibilities: string[];
  qualifications: string[];
  skills: string[];

  work_authorization: {
    work_permit: boolean;
    s_pass: boolean;
    employment_pass: boolean;
    visa_sponsorship: boolean;
    eligible_nationalities: string[];
  };
}
```

Interface tersebut adalah acuan, bukan pengganti audit struktur JSON aktual. Sesuaikan tipe data, nullable fields, dan nested objects dengan data sumber.

## 10. Error Handling

Implementasikan:
- Loading skeleton.
- Fetch error state.
- Retry button.
- Empty search result.
- Invalid job ID.
- Missing optional fields.
- Null value handling.
- Invalid JSON response.
- Duplicate ID handling.
- Network failure handling.

Jangan menampilkan:
- `null`
- `undefined`
- `[object Object]`

Jangan menampilkan data pekerjaan pengganti jika API gagal.

## 11. Functional Checklist

- [ ] Fetch GitHub RAW JSON.
- [ ] Menampilkan seluruh lowongan.
- [ ] Grid 2 kolom pada mobile.
- [ ] Responsive tablet dan desktop.
- [ ] Realtime search.
- [ ] Dynamic category filter.
- [ ] Kombinasi search dan filter.
- [ ] Job card clickable.
- [ ] JobDetailPage berdasarkan ID.
- [ ] Informasi detail lengkap.
- [ ] Salary formatting.
- [ ] Work authorization.
- [ ] Location information.
- [ ] Open in Maps.
- [ ] Browser Back dan Forward.
- [ ] Loading state.
- [ ] Error state.
- [ ] Empty state.
- [ ] Retry fetching.
- [ ] Null handling.
- [ ] Tidak ada dummy data.
- [ ] Tidak ada horizontal overflow.

## 12. Final Execution Instructions

Bangun aplikasi Singapore Jobs secara langsung di Gemini Canvas.

Jangan hanya membuat desain statis, prototype, atau screenshot. Implementasikan aplikasi yang benar-benar berfungsi dengan data aktual dari GitHub.

Urutan pengerjaan:
1. Audit struktur JSON dari GitHub.
2. Identifikasi seluruh field dan nested objects.
3. Buat TypeScript data model.
4. Implementasikan data fetching.
5. Implementasikan MainPage.
6. Implementasikan Job Card dengan Grid 2 kolom.
7. Implementasikan Search dan Category Filter.
8. Implementasikan JobDetailPage.
9. Implementasikan routing.
10. Implementasikan iOS UI Design System.
11. Implementasikan responsive layout.
12. Uji seluruh interaksi dan navigasi.

### Acceptance Criteria

Aplikasi dinyatakan selesai apabila:
1. MainPage berhasil mengambil data dari GitHub.
2. Seluruh lowongan tersedia ditampilkan.
3. Katalog menggunakan Grid 2 kolom pada mobile.
4. Search dan filter berfungsi.
5. Setiap Job Card membuka detail pekerjaan yang benar.
6. JobDetailPage menampilkan informasi JSON aktual.
7. Tampilan konsisten dengan iOS UI Kit.
8. Responsif pada berbagai ukuran layar.
9. Tidak ada dummy data.
10. Tidak ada error kritis.

**Mulai implementasi sekarang. Jangan berhenti pada tahap perencanaan.**
