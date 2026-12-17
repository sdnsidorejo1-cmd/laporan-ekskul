# Panduan Migrasi: Backend Apps Script, Frontend GitHub Pages

## A. Backend (Apps Script)
1. Buka proyek Apps Script yang sekarang, ganti seluruh isi `Code.gs` dengan yang baru.
2. File HTML `Index` boleh dihapus (sudah tidak dipakai).
3. Jalankan `setupDatabase` sekali.
4. **Deploy > Kelola deployment > ikon pensil > Versi: Versi baru**. Jalankan sebagai **Saya**, akses **Siapa saja**. Deploy.
5. Salin URL yang berakhiran `/exec`. Buka di browser; harus muncul teks `API Laporan Ekstrakurikuler aktif`.

## B. Siapkan folder
1. Ekstrak `frontend-ekskul.zip` ke `Documents\frontend-ekskul`. Di dalamnya harus langsung ada `index.html`.
2. Buka `config.js` dengan Notepad, ganti `TEMPEL_URL_EXEC_DI_SINI` dengan URL `/exec`. Simpan.

## C. GitHub (PowerShell)
1. Pasang Git: https://git-scm.com/download/win. Buat akun di https://github.com.
2. Sekali saja:
```
git config --global user.name "Nama Anda"
git config --global user.email "email-akun-github@contoh.com"
```
3. Di GitHub: **+ > New repository**, nama `ekskul-sidorejo1`, **Public**, jangan centang README.
4. Masuk folder dan pastikan `index.html` terlihat:
```
cd $HOME\Documents\frontend-ekskul
dir
```
5. Kirim ke GitHub (ganti USERNAME):
```
git init
git add .
git commit -m "Upload pertama"
git branch -M main
git remote add origin https://github.com/USERNAME/ekskul-sidorejo1.git
git push -u origin main
```
Jika diminta password, gunakan **Personal Access Token** (GitHub > Settings > Developer settings > Tokens (classic), centang `repo`). Jika muncul jendela login browser, cukup masuk.

## D. Aktifkan Pages
Repository > **Settings > Pages** > Source: **Deploy from a branch** > `main` / `/ (root)` > Save.
Tunggu 1-2 menit: `https://USERNAME.github.io/ekskul-sidorejo1/`

## E. Jika ada perubahan
```
git add .
git commit -m "Perbarui"
git push
```
Lalu tekan Ctrl+Shift+R di browser.
