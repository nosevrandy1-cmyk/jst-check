# 🚀 Deploy TANPA Git - Cara Termudah

## Langkah 1: Buat File ZIP

1. Buka folder `d:\JST Check`
2. Select semua files dan folders
3. Klik kanan → Send to → Compressed (zipped) folder
4. Nama: `jst-check.zip`

## Langkah 2: Deploy ke Render

### A. Buat Akun
1. Buka: https://render.com
2. Sign Up dengan email atau Google account
3. Verify email Anda

### B. Create Web Service
1. Login ke Render Dashboard
2. Klik **"New +"** → **"Web Service"**
3. Pilih **"Build and deploy from a Git repository"**
   - ATAU scroll ke bawah pilih **"Deploy without Git"**

### C. Upload & Configure

**Jika ada opsi upload ZIP:**
- Upload file `jst-check.zip`

**Jika harus pakai Git:**
- Buat repository di GitHub dulu (lihat Option B di bawah)

**Settings:**
```
Name: jst-check
Environment: Node
Build Command: cd server && npm install
Start Command: cd server && npm start
Plan: Free (gratis)
```

**Environment Variables (optional):**
```
NODE_ENV = production
```

4. Klik **"Create Web Service"**
5. Tunggu 5-10 menit
6. **URL Live:** `https://jst-check.onrender.com`

---

## Option B: Deploy dengan GitHub (Lebih Baik)

Jika Render meminta Git repository:

### Step 1: Install Git
1. Download: https://git-scm.com/download/win
2. Install dengan default settings
3. Restart PowerShell/Terminal

### Step 2: Install Node.js
1. Download: https://nodejs.org/ (LTS version)
2. Install
3. Restart PowerShell/Terminal

### Step 3: Upload ke GitHub

```powershell
# Buka PowerShell di folder project
cd "d:\JST Check"

# Initialize Git
git init

# Add all files
git add .

# Commit
git commit -m "JST Check - Indonesian Typo Checker"

# Buat repository di GitHub.com terlebih dahulu
# Nama: jst-check, Public

# Connect ke GitHub (ganti USERNAME dengan username GitHub Anda)
git remote add origin https://github.com/USERNAME/jst-check.git
git branch -M main
git push -u origin main
```

### Step 4: Deploy di Render
1. Login Render
2. New Web Service
3. Connect GitHub repository
4. Deploy!

---

## Option C: Deploy ke Netlify (Drop & Deploy)

Cara paling simpel:

1. **Buka**: https://app.netlify.com/drop
2. **Drag & Drop** folder `d:\JST Check` ke browser
3. **Wait** untuk deployment
4. **Done!** URL: `https://random-name.netlify.app`

⚠️ **Note:** Netlify cocok untuk static sites, untuk full-stack seperti JST Check lebih baik pakai Render.

---

## Troubleshooting

### ❓ Tidak punya GitHub account?
**Solusi:** Buat di https://github.com/signup (gratis)

### ❓ Git/Node.js tidak terinstall?
**Solusi:** Download dan install:
- Git: https://git-scm.com/download/win
- Node.js: https://nodejs.org/

### ❓ Render meminta payment method?
**Solusi:** Free tier tidak perlu kartu kredit, skip billing info

---

## Verifikasi Setelah Deploy

Buka URL live Anda, test:
- ✅ Background particles muncul
- ✅ Bisa ketik di editor
- ✅ Button "Periksa" bekerja
- ✅ Highlighting muncul

---

**Butuh bantuan?** 
1. Install Git & Node.js dulu
2. Atau gunakan Netlify Drop (drag & drop)
3. Beri tahu saya jika ada error!
