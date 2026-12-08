# Vocabify — English Vocabulary Lab (Static HTML + CSS + JS)

Versi **100% statis (HTML, CSS, JavaScript murni)** dari aplikasi belajar kosakata bahasa Inggris **Vocabify** — tanpa PHP, tanpa MySQL, dan siap langsung di-hosting gratis di **GitHub Pages**.

## Fitur Utama
- **Desain & Warna Konsisten**: Tema Neo-Brutalist pastel khas Vocabify, animasi halus (`vocabify-fx.js`), dan musik belajar Web Audio otomatis dengan tombol kontrol di pojok kanan bawah.
- **Kamus Tematik 3-Kolom** ([vocabulary.html](vocabulary.html)): 44 kosakata kurasi across 4 topik (*Daily Conversation*, *Academic*, *Technology*, *Travel & Culture*) dan 3 level kesulitan, lengkap dengan fonetik, nuansa makna, sinonim, audio pelafalan **US & UK**, **Mode Hafalan**, bookmark kata tersimpan, dan latihan kalimat sendiri (`localStorage`).
- **Flashcard 3D** ([setup.html](setup.html?feature=flashcard) &rarr; [flashcard.html](flashcard.html)): Kartu bolak-balik interaktif dengan efek suara dan pelafalan.
- **Quiz Pilihan Ganda & Kata Rumpang** ([quiz.html](quiz.html), [kata-rumpang.html](kata-rumpang.html)): Pembahasan instan per soal, confetti reward, review jawaban salah, dan penyimpanan skor otomatis.
- **Akun & Riwayat Lokal** ([login.html](login.html), [register.html](register.html), [hasil.html](hasil.html)): Mendukung login/daftar akun langsung di browser via `localStorage` (tersedia akun demo: username `nabilah`, password `password123`).

## Cara Upload & Hosting Gratis ke GitHub Pages
1. Buat repository baru di GitHub (misalnya bernama `vocabify-web`, visibilitas **Public**).
2. Buka halaman repository tersebut, klik **Add file &rarr; Upload files** (atau ekstrak file `project4-static-github.zip` lalu tarik semua isi folder `project4-static` — pastikan `index.html` dan folder `assets/` berada di root repository).
3. Klik **Commit changes**.
4. Masuk ke menu **Settings &rarr; Pages**.
5. Pada bagian **Build and deployment &rarr; Source**, pilih **Deploy from a branch**.
6. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu 1–2 menit, lalu buka link GitHub Pages milikmu (`https://<username>.github.io/<nama-repo>/`).

## Uji Coba Lokal di XAMPP
Jika XAMPP Apache menyala, proyek ini juga dapat langsung dibuka di:
- `http://localhost/project4-static/`
