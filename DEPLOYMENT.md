# 🎂 Website Ulang Tahun Lixie - Deployment Guide

## ✨ Tentang Website Ini

Website ulang tahun special untuk Lixie yang dibuat dengan penuh cinta! 💖

### Fitur Utama:
- 🔐 Password protection (22122024)
- 🎵 **Musik yang tetap bermain saat pindah halaman** (FIXED!)
- 💕 Timeline cerita romantis
- 🎮 Interactive question dengan tombol yang lucu
- 💌 Love message dari Ryzen
- 🎉 Confetti & animasi romantis
- 📱 100% Mobile responsive
- ✨ Transisi halaman yang smooth dan romantis

---

## 📦 LANGKAH 1: Siapkan File Musik MP3

**WAJIB!** Sebelum deploy, masukkan file MP3 ke folder yang sesuai:

```
music/
├── sedih/
│   ├── menerima-luka.mp3
│   ├── bersenja-gurau.mp3
│   └── dirimu-yang-dulu.mp3
│
├── mood/
│   ├── mistletoe.mp3
│   ├── 18.mp3
│   └── trouble.mp3
│
├── semangat/
│   ├── payphone.mp3
│   ├── perfect.mp3
│   └── where-we-are.mp3
│
└── favorit/
    ├── kota-ini.mp3
    ├── masa-ini.mp3
    └── 8-letters.mp3
```

⚠️ **Penting:** Nama file MP3 harus PERSIS seperti di atas!

---

## 🚀 CARA 1: Deploy ke Netlify (Paling Mudah!)

### Metode A: Drag & Drop

1. **Buka:** https://app.netlify.com/drop
2. **Drag & drop** seluruh folder yang sudah berisi file MP3
3. **Done!** Website langsung online! 🎉

### Metode B: Via Dashboard Netlify

1. **Login** ke https://app.netlify.com
2. Klik **"Add new site"** → **"Deploy manually"**
3. **Drag & drop** folder yang sudah berisi MP3
4. Tunggu beberapa detik
5. **Website live!** 🚀

### Metode C: Deploy dari GitHub + Auto Deploy

#### Step 1: Push ke GitHub

```bash
# Di terminal, masuk ke folder website
cd /path/to/birthday-lixie

# Initialize git jika belum
git init

# Tambahkan semua file
git add .

# Commit
git commit -m "Birthday website for Lixie 🎂💕"

# Buat repository baru di GitHub, lalu:
git remote add origin https://github.com/USERNAME/birthday-lixie.git

# Push ke GitHub
git push -u origin main
```

#### Step 2: Connect ke Netlify

1. Login ke https://app.netlify.com
2. Klik **"Add new site"** → **"Import an existing project"**
3. Pilih **"GitHub"** dan authorize Netlify
4. Pilih repository **birthday-lixie**
5. **Build settings:**
   - **Build command:** `yarn build`
   - **Publish directory:** `build`
6. Klik **"Deploy site"**
7. **Done!** Netlify akan auto-deploy setiap kali kamu push ke GitHub!

---

## 🌐 CARA 2: Deploy ke GitHub Pages

### Step 1: Edit package.json

Tambahkan homepage di `frontend/package.json`:

```json
{
  "homepage": "https://USERNAME.github.io/birthday-lixie",
  ...
}
```

### Step 2: Install gh-pages

```bash
cd frontend
yarn add gh-pages --dev
```

### Step 3: Tambah Scripts

Edit `frontend/package.json`, tambahkan di `scripts`:

```json
"scripts": {
  "predeploy": "yarn build",
  "deploy": "gh-pages -d build",
  ...
}
```

### Step 4: Deploy!

```bash
yarn deploy
```

Website akan live di: `https://USERNAME.github.io/birthday-lixie`

---

## 🔧 CARA 3: Deploy ke Vercel

### Via CLI:

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
cd /path/to/birthday-lixie
vercel

# Untuk production
vercel --prod
```

### Via Dashboard:

1. Login ke https://vercel.com
2. Klik **"Add New"** → **"Project"**
3. Import dari GitHub repository
4. Vercel akan auto-detect React dan deploy!

---

## 📝 Troubleshooting

### Musik Tidak Bermain?

✅ **SUDAH DIPERBAIKI!** Musik sekarang akan tetap bermain saat pindah halaman.

Jika masih ada masalah:
1. Pastikan file MP3 sudah ada di folder `music/`
2. Pastikan nama file MP3 PERSIS seperti yang disebutkan
3. Clear cache browser (Ctrl+Shift+R)

### Password Tidak Bekerja?

Password yang benar: **22122024**

### Website Tidak Loading?

1. Check console browser (F12) untuk error
2. Pastikan semua file sudah ter-upload
3. Clear cache dan reload

---

## 🎯 Custom Domain (Opsional)

### Di Netlify:

1. Go to **Site settings** → **Domain management**
2. Klik **"Add custom domain"**
3. Follow instruksi untuk update DNS

### Di Vercel:

1. Go to **Project settings** → **Domains**
2. Add your custom domain
3. Update DNS records

---

## 💝 Testing Sebelum Share

**Checklist sebelum share ke Lixie:**

- [ ] Password (22122024) berfungsi
- [ ] Semua musik bisa diputar
- [ ] Musik tetap bermain saat pindah halaman ✨
- [ ] Timeline muncul dengan benar
- [ ] Question page tombol "Tidak" nya lucu (kabur)
- [ ] Love message muncul
- [ ] Confetti animation works
- [ ] Test di mobile (Android)
- [ ] Test di laptop/desktop
- [ ] Tidak ada "Made with Emergent" badge ✅

---

## 📱 Cara Share ke Lixie

1. **Copy link** dari Netlify/Vercel/GitHub Pages
2. **Test sekali lagi** di browser incognito
3. **Screenshot** halaman password sebagai teaser
4. **Share** link + hint password: "Tanggal kita mulai bersama~"
5. **Tunggu** reaksi Lixie yang pasti senang! 🥰

---

## 🎁 Easter Eggs

- Tombol "Tidak" di question page akan kabur dan mengecil
- Tombol "Iya" akan membesar tiap kali tombol "Tidak" dikaburi
- Floating hearts dan petals di berbagai halaman
- Confetti celebration di beberapa momen special
- Music player floating di kanan bawah dengan animasi

---

## 💖 Pesan dari Developer

Website ini dibuat dengan penuh cinta untuk Lixie! 🎂✨

**Special features yang sudah diperbaiki:**
- ✅ Musik tetap bermain saat pindah halaman (using React Context)
- ✅ Transisi halaman yang smooth dan romantis (using Framer Motion)
- ✅ Badge "Made with Emergent" sudah dihapus
- ✅ Fully responsive untuk mobile & desktop

Semoga Lixie suka! Happy 22nd Birthday! 🎉💕

---

## 📞 Need Help?

Kalau ada masalah saat deploy, cek:
1. Documentation masing-masing platform
2. Browser console untuk error messages
3. Pastikan semua dependencies sudah terinstall

**Dibuat dengan 💖 by Ryzen untuk Lixie**
