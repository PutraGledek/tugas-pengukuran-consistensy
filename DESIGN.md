# OncoCare Design System
Design system untuk Rumah Sakit Khusus Kanker (Oncology Center) dengan fokus konsistensi, keterbacaan tinggi, dan pengalaman pengguna yang tenang untuk audiens usia 40-70 tahun.

## Palet Warna
Konsisten, kontras tinggi, dan menenangkan.

| Warna       | Hex Code   | Kegunaan                                                                 |
|-------------|------------|--------------------------------------------------------------------------|
| Deep Navy   | `#0F172A`  | Teks utama, navbar, footer, elemen gelap                                |
| Teal        | `#0D9488`  | Aksen (tombol, border hover, ikon background), primary action           |
| Teal Hover  | `#0F766E`  | State hover untuk tombol teal                                            |
| Light Gray  | `#F8FAFC`  | Background halaman, background kartu                                     |
| White       | `#FFFFFF`  | Background kartu, background section                                     |
| Yellow      | `#EAB308`  | Rating bintang                                                           |

## Tipografi
Font sans-serif yang jelas dan tebal untuk keterbacaan maksimal.

- **Font Family**: `'Inter', sans-serif`
- **Fallback**: `system-ui, -apple-system, sans-serif`

### Skala Ukuran Font
| Elemen               | Ukuran Font (Tailwind) | Berat Font |
|----------------------|-------------------------|------------|
| Hero Headline        | `text-4xl` → `text-6xl` | `font-extrabold` |
| Section Headline     | `text-3xl` → `text-4xl` | `font-extrabold` |
| Sub-Headline         | `text-lg` → `text-xl`   | `font-normal` / `opacity-90` |
| Judul Kartu          | `text-xl`               | `font-bold` |
| Body Text            | `text-base` → `text-lg` | `font-normal` / `opacity-80-85` |
| Label/Keterangan     | `text-sm`               | `font-normal` / `opacity-70` |

## Spacing & Layout
Konsisten dan predictable untuk kenyamanan pengguna.

### Padding Section
- **Small**: `py-16`
- **Medium**: `py-20`
- **Large**: `py-24`

### Gap Grid
- **Kartu Layanan**: `gap-8`
- **Testimoni**: `gap-8`

### Padding Kartu
- Semua kartu: `p-8`

## Komponen

### 1. Navbar
- **Background**: `bg-[#0F172A]`
- **Height**: `h-20`
- **Shadow**: `shadow-lg`
- **Position**: `sticky top-0 z-50`
- **Menu Item**: `text-white text-lg font-semibold hover:text-[#0D9488] transition-colors`
- **Tombol Hotline**: `bg-[#0D9488] hover:bg-[#0F766E] text-white text-lg font-bold px-6 py-3 rounded-lg transition-colors`

### 2. Tombol Utama (CTA)
- **Background**: `bg-[#0D9488]`
- **Hover**: `bg-[#0F766E]`
- **Text**: `text-white font-bold`
- **Padding**: `px-10 py-4`
- **Border Radius**: `rounded-xl`
- **Shadow**: `shadow-lg`
- **Transisi**: `transition-colors`

### 3. Kartu Layanan
- **Background**: `bg-[#F8FAFC]`
- **Border Default**: `border-2 border-transparent`
- **Border Hover**: `hover:border-[#0D9488]`
- **Border Radius**: `rounded-2xl`
- **Padding**: `p-8`
- **Shadow Default**: `shadow-md`
- **Shadow Hover**: `hover:shadow-xl`
- **Transisi**: `transition-all`
- **Ikon Background**: `w-16 h-16 bg-[#0D9488] bg-opacity-10 rounded-xl`

### 4. Kartu Testimoni
- **Background**: `bg-white`
- **Border Radius**: `rounded-2xl`
- **Padding**: `p-8`
- **Shadow Default**: `shadow-md`
- **Shadow Hover**: `hover:shadow-xl`
- **Transisi**: `transition-shadow`
- **Avatar**: `w-14 h-14 bg-[#0D9488] rounded-full flex items-center justify-center text-white text-xl font-bold`

### 5. Footer
- **Background**: `bg-[#0F172A]`
- **Text**: `text-white`
- **Padding**: `py-16` → `py-20`
- **Border Top (Copyright)**: `border-t border-white border-opacity-20`

## Aturan Konsistensi
1. **Selalu gunakan utility class Tailwind** untuk spacing, warna, dan tipografi
2. **Jangan menambahkan warna baru** tanpa alasan yang kuat
3. **Tombol harus selalu memiliki state hover** dengan warna `#0F766E`
4. **Semua kartu harus memiliki shadow dan transisi** untuk interaksi yang jelas
5. **Keterbacaan优先**: Kontras minimal 4.5:1 untuk teks body, 3:1 untuk teks besar