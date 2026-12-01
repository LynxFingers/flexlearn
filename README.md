# FlexLearn – LMS Flex Model (Pemrograman Web Dasar)

## Instalasi
1. `npm install`
2. Salin `.env.example` → `.env.local`, isi URL, anon key, dan service role key dari Supabase (Project Settings → API).
3. Di Supabase SQL Editor jalankan berurutan: `0001_schema.sql` → `0002_rls.sql` → `0004_rpc_quiz.sql` → `0005_storage.sql`. (Belum pernah diuji; perbaiki bila ada error.)
4. Authentication → Providers → Email. Untuk demo, matikan "Confirm email" agar pendaftaran siswa langsung bisa masuk.
5. `npm run seed` membuat akun demo (sandi `Flexlearn123!`): `admin@`, `guru@`, `siswa1@`, `siswa2@` `flexlearn.test`, plus 1 course, 4 modul, lesson, kuis.
6. `npm run dev` → http://localhost:3000

## Deploy (Vercel)
Impor repo, isi `NEXT_PUBLIC_SUPABASE_URL` dan `NEXT_PUBLIC_SUPABASE_ANON_KEY` saja. **Jangan** isi service role key di Vercel.

## Status fitur
Lihat tabel di `HANDOFF.md` (sumber kebenaran, diperbarui tiap tahap).

## Rute utama
Siswa: `/siswa`, `/siswa/courses`, `/siswa/assignments` · Guru: `/guru`, `/guru/courses`, `/guru/quiz/[id]`, `/guru/students/[courseId]/[studentId]`, `/guru/grading`, `/guru/analytics` · Admin: `/admin`, `/admin/courses`, `/admin/analytics` · Bersama: `/forum`, `/consultations`, `/settings/profile` · Publik: `/login`, `/register`, `/forgot-password`.
Di Supabase: Authentication → URL Configuration, tambahkan `<domain>/auth/callback` ke Redirect URLs agar reset sandi berfungsi.
