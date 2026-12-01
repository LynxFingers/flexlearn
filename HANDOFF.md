# HANDOFF – FlexLearn LMS (Flex Model, Pemrograman Web Dasar)

Dokumen serah-terima untuk AI/pengembang yang melanjutkan pekerjaan. Baca seluruhnya sebelum menulis kode. Bahasa kerja pengguna: Indonesia (jawaban singkat, natural, langsung kirim file).

## Konteks
Proyek akademik Blended Learning (PTIK Unimed). Aplikasi LMS **FlexLearn** menerapkan **Flex Model**: belajar online mandiri sebagai pusat, guru sebagai fasilitator, progres berdasarkan penguasaan. **Dilarang** memakai rotasi kelompok terjadwal sebagai mekanisme utama; pertemuan sinkron (`meetings`) hanya pendampingan opsional, bukan syarat pindah modul.

Stack: Next.js App Router, React, TypeScript, Tailwind, Supabase (Postgres/Auth/Storage/Realtime), Lucide React, Recharts, CodeMirror/Monaco.
Desain: modern, minimalis; primary #2563EB, background putih/#F8FAFC, teks navy, aksen hijau untuk progres. Sidebar + topbar, card dashboard, grafik, tabel, modal, toast, skeleton, empty/error state, responsif.

Role: **admin** (kelola user/kelas/mapel/statistik/hak akses), **guru** (kelas, modul, upload, kuis, tugas, pendampingan, monitoring, nilai), **siswa** (belajar, video, editor kode, kuis, tugas, forum, konsultasi, nilai, progres).

Kurikulum (1 course "Pemrograman Web Dasar"): M1 Pengenalan HTML · M2 Elemen HTML · M3 Pengenalan CSS · M4 Proyek Website (proyek sumatif). Tiap modul: materi, video, contoh kode, latihan mandiri, kuis formatif, status penguasaan.

Halaman wajib (18): Landing, Login, Register, Dashboard Admin/Guru/Siswa, Course Mgmt, Module Mgmt, Learning Materials, Video Learning, Code Editor, Quiz, Assignment, Forum, Consultation, Student Monitoring, Learning Analytics, Profile Settings.

## Status tahap (diperbarui sesi lanjutan)
Semua kode di bawah **belum dijalankan** di Supabase nyata dan **belum di-build** pada sesi terakhir (sandbox tanpa jaringan/node_modules; hanya cek sintaks TS lolos). Langkah pertama berikutnya: `npm install && npx tsc --noEmit && npm run build`, perbaiki error tipe bila ada.

| Tahap | Isi | Status |
|---|---|---|
| 1 | Analisis, arsitektur, ERD, skema DB, RLS, RPC kuis, storage | Draf selesai, belum diuji di Supabase |
| 2 | Setup Next.js + Supabase client | Selesai (build lolos di sesi sebelumnya, sebelum penambahan baru) |
| 3 | Auth + role + middleware | Login/register/logout, proteksi route, blokir nonaktif, **lupa sandi + /auth/callback** (baru). Belum diuji |
| 4 | Dashboard + manajemen course | Dashboard siswa/guru/admin ada. CRUD kelas/modul/materi/tugas (buat, **edit, hapus**, terbitkan) lewat `components/CourseManager.tsx`, dipakai `/guru/courses/[id]` dan **`/admin/courses/[id]`**. **Admin CRUD kelas** (`/admin/courses`, pilih guru pengampu). Belum diuji |
| 5 | Modul, materi, video, editor | Renderer markdown aman, `code_snapshot`, form guru tambah/edit/hapus materi, **upload PDF/gambar materi** (bucket `lesson-files`, signed URL 1 jam). Editor kode masih textarea + iframe sandbox; **CodeMirror belum** (butuh `npm install`, tidak bisa diverifikasi di sandbox tanpa jaringan). Belum diuji |
| 6 | Kuis + tugas | **Kuis builder guru/admin** (`/guru/quiz/[id]`, `/admin/quiz/[id]`: buat kuis per modul, tambah/hapus soal PG & benar/salah, pengaturan kuis). **Timer + kirim otomatis + riwayat percobaan** di sisi siswa. Tugas: guru buat, siswa kirim + upload, guru menilai. Belum diuji. Belum: edit soal (hapus lalu buat ulang) |
| 7 | Konsultasi + forum | **Selesai (dasar)**: `/forum`, `/forum/[id]`, `/consultations`, `/consultations/[id]` (dipakai siswa & guru), status terbuka/dibalas/selesai. Belum: realtime, notifikasi |
| 8 | Monitoring + rekomendasi | Tabel bimbingan (progres dihitung per kelas), **detail per siswa** (`/guru/students/[courseId]/[studentId]`), `/guru/analytics`, **`/admin/analytics`** (per kelas). Belum diuji |
| 9 | Testing/debug/optimasi | **Belum** (uji RLS 3 akun wajib) |
| 10 | Deployment + README | README dasar; deploy belum dicoba |

Seluruh 18 halaman wajib kini sudah ada kodenya (semua **belum dijalankan/di-build**). Lihat `PROGRESS.md` untuk log sesi.

Catatan teknis sesi ini: form insert/update memakai komponen generik `components/InsertForm.tsx` (+ `RowAction.tsx`); keamanan tetap bergantung pada RLS, jadi kegagalan policy akan muncul sebagai pesan error di form. Asumsi yang perlu diuji: policy update `profiles` mengizinkan siswa mengubah `full_name` sendiri; guru dapat `select` baris `submissions`/`quiz_attempts` kelasnya (policy sudah ditulis, belum diuji).

## File yang sudah ada
- `docs/ARCHITECTURE.md` – ERD (mermaid), struktur folder target, keputusan desain, aturan rekomendasi, kontrak untuk frontend.
- `supabase/migrations/0001_schema.sql` – 19 tabel, enum, index, trigger `updated_at`, trigger profil otomatis (role selalu `siswa`). **Belum diuji.**
- `supabase/migrations/0002_rls.sql` – helper + RLS semua tabel + view `public_profiles`. Sudah direvisi (lihat di bawah). **Belum diuji.**
- `supabase/migrations/0004_rpc_quiz.sql` – `get_quiz_questions`, `start_quiz_attempt`, `submit_quiz_attempt`. **Belum diuji.**
- `supabase/migrations/0005_storage.sql` – bucket `lesson-files` & `submissions` + storage policy. **Belum diuji.**
- `scripts/seed.mjs` (menggantikan 0003_seed.sql) – akun demo via Auth admin API + konten. **Belum diuji.**
- `src/` – kode Next.js tahap 2–8 sebagian (lihat tabel). `src/lib/recommendations.ts`, `src/middleware.ts`, `src/components/*`.

Urutan menjalankan: 0001 → 0002 → 0004 → 0005 (→ seed).

## Revisi RLS (hasil tinjauan)
- `quiz_attempts`: tidak ada policy insert siswa; attempt hanya via RPC (mencegah `passed` palsu & bypass `max_attempts`).
- `submissions`: siswa tidak bisa mengisi `teacher_comment`/`graded_at`, wajib terdaftar di kelas; ada policy update (kirim ulang sebelum dinilai).
- `courses_select`: kelas published terlihat semua user login (katalog); `enr_self_insert` hanya ke kelas published.
- `profiles`: siswa tidak bisa mengubah `is_active`; nama/avatar pengguna lain lewat view `public_profiles` (email tidak terbuka).
- `lesson_progress`, `disc_update`, `fb_write` diperketat.

## Yang HARUS dikerjakan berikutnya
0. `npm install`, `npx tsc --noEmit`, `npm run build`; perbaiki error.
1. Jalankan 0001, 0002, 0004, 0005 di Supabase SQL editor; perbaiki error jika ada (belum pernah dijalankan).
2. (Sudah ada `scripts/seed.mjs`, belum diuji; sesuaikan bila perlu) Seed: 1 admin, 1 guru, beberapa siswa demo (via Supabase Auth admin API/script, bukan insert langsung ke `auth.users`), course + 4 modul + lesson + kuis + soal. Promosi role guru/admin lewat service role.
3. Uji RLS & RPC dengan tiga akun (admin, guru, siswa): siswa tidak bisa baca `questions`, ubah `role`/`score`, atau melebihi `max_attempts`.
4. Sisa: CodeMirror, edit soal kuis, realtime/notifikasi forum & konsultasi, uji RLS 3 akun, deploy ke Vercel.

## Celah yang diketahui
- Akun `is_active = false` belum diblokir di policy; tangani di middleware (atau tambahkan cek di helper).
- Attempt kuis yang kedaluwarsa tetap dihitung sebagai percobaan terpakai.
- Penilaian jawaban: perbandingan teks case-insensitive setelah trim; `correct_answer` harus ditulis konsisten dengan nilai yang dikirim klien.

## Aturan keamanan (jangan dilanggar)
- Service role key hanya di server/script; jangan di `NEXT_PUBLIC_*`.
- Role tidak boleh berasal dari metadata klien; siswa tidak boleh mengubah `role`, `score`, atau `correct_answer`.
- Editor kode: iframe `sandbox="allow-scripts"` tanpa `allow-same-origin`.
- Cek RLS dengan tiga akun berbeda sebelum menyatakan selesai.

## Aturan kerja
- Kerjakan berurutan; jangan lompat tahap sebelum yang lama berjalan.
- Jangan buat satu file raksasa; struktur profesional.
- Semua fitur harus terhubung ke database, bukan sekadar UI.
- Laporkan status fitur secara transparan (selesai / sebagian / belum / belum diuji).
- Setelah tiap tahap, perbarui tabel status di file ini.
