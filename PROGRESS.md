# PROGRESS – Log sesi lanjutan FlexLearn

Tanggal: 1 Desember 2026. Sandbox tanpa jaringan: `npm install`, `tsc` penuh, `next build`, dan Supabase **tidak bisa dijalankan**. Satu-satunya verifikasi: cek sintaks TypeScript (`tsc --noResolve`, tanpa error sintaks) dan `node --check` pada seed. **Tidak ada fitur di bawah yang sudah diuji berjalan.**

## Selesai di sesi ini (kode ditulis, belum diuji)
- `InsertForm`: prop `initial` untuk mode edit; saat insert, kolom kosong **dilewati** (sebelumnya dikirim `null` dan melanggar NOT NULL pada kolom berdefault seperti `mastery_threshold`, `passing_score`, `max_score`).
- `DeleteButton` generik (konfirmasi + pesan error RLS).
- `CourseManager` (server component bersama guru & admin): edit/hapus kelas, modul, materi, tugas, kuis; tambah kuis; upload PDF/gambar materi.
- `QuizBuilder` + `QuestionForm`: guru/admin membuat soal pilihan ganda & benar/salah; validasi jawaban benar harus sama dengan salah satu opsi (sesuai penilaian RPC yang case-insensitive).
- Siswa: timer kuis (kirim otomatis saat habis; batas sebenarnya dipaksa RPC), riwayat percobaan & sisa percobaan, tampilan PDF/gambar materi via signed URL.
- Guru: halaman detail per siswa; tabel monitoring kini menghitung progres **per kelas** (sebelumnya membagi dengan total semua materi).
- Admin: `/admin/courses` (buat kelas + pilih guru), `/admin/courses/[id]`, `/admin/quiz/[id]`, `/admin/analytics`; navigasi diperbarui.

## Belum dikerjakan
- CodeMirror (butuh paket npm; editor masih textarea + iframe sandbox).
- Edit soal kuis (saat ini hapus lalu buat ulang); edit tenggat tugas (field kosong saat edit diubah jadi null).
- Realtime & notifikasi forum/konsultasi.
- Halaman publik landing masih dasar.
- Pengujian: `npm install && npx tsc --noEmit && npm run build`; jalankan migrasi 0001→0002→0004→0005; `npm run seed`; **uji RLS dengan 3 akun** (siswa tidak bisa baca `questions`, ubah `role`/`score`, atau melebihi `max_attempts`; guru hanya melihat kelasnya); deploy Vercel.

## Risiko yang perlu dicek pertama kali
1. Error tipe TS karena tidak pernah di-build bersama perubahan terbaru (kemungkinan di join Supabase bertipe `any`).
2. Edit tenggat tugas: field `datetime-local` tidak diisi awal, sehingga mengosongkannya saat edit menghapus tenggat.
3. Policy `courses_write` mengizinkan guru mengubah `teacher_id` kelasnya sendiri; pertimbangkan membatasinya.
4. Hapus kelas/modul memakai `on delete cascade`: data siswa ikut hilang, hanya dilindungi dialog konfirmasi.
5. Edit materi tidak bisa mengubah urutan (`position`).
