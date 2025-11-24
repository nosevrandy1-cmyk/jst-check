# 🚀 Quick Deploy - JST Check

## Cara Tercepat: Deploy ke Render (5 Menit)

### Step 1: Upload ke GitHub

```bash
# 1. Inisialisasi Git
cd "d:\JST Check"
git init

# 2. Add semua files
git add .

# 3. Commit
git commit -m "Initial commit - JST Check Indonesian Typo Checker"

# 4. Buat repository baru di GitHub.com
# Nama: jst-check
# Public/Private: Terserah
# DON'T initialize with README

# 5. Push ke GitHub (ganti USERNAME dengan username GitHub Anda)
git remote add origin https://github.com/USERNAME/jst-check.git
git branch -M main
git push -u origin main
```

---

### Step 2: Deploy ke Render

1. **Buka Render**: https://render.com
2. **Sign Up/Login** dengan GitHub account
3. **New Web Service**: Klik "New +" → "Web Service"
4. **Connect Repository**: Pilih repository "jst-check"
5. **Configure**:
   - Name: `jst-check`
   - Environment: `Node`
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Plan: **Free**
6. **Klik "Create Web Service"**
7. **Tunggu 5-10 menit** untuk deployment selesai
8. **Done!** URL live Anda: `https://jst-check.onrender.com`

---

## Alternatif: Deploy dengan Vercel CLI

### Step 1: Install Vercel CLI

```powershell
npm install -g vercel
```

### Step 2: Login

```powershell
vercel login
```

### Step 3: Deploy

```powershell
cd "d:\JST Check"
vercel

# Ikuti prompt, tekan Enter untuk default
# Lalu deploy ke production:
vercel --prod
```

**URL Live**: https://jst-check.vercel.app

---

## Testing URL Live

Setelah deploy, test di URL live Anda:

### ✅ Checklist
- [ ] Background particles muncul dan bergerak
- [ ] Bisa mengetik di editor
- [ ] Klik "Periksa" berfungsi
- [ ] Kata salah highlight merah
- [ ] Kata asing highlight kuning
- [ ] Button "Fix" bekerja
- [ ] Button "Valid" bekerja

---

## Troubleshooting

### ❌ "Git is not recognized"
Install Git dari: https://git-scm.com/downloads

### ❌ Build failed di Render
- Cek logs di Render dashboard
- Pastikan `package.json` ada di root directory
- Pastikan semua dependencies terinstall

### ❌ API tidak berfungsi
- Cek Environment Variables di platform
- Set `NODE_ENV=production`
- Cek logs untuk error messages

---

## Update Aplikasi

Setelah deploy, untuk update:

```bash
# Edit code Anda
# Lalu:
git add .
git commit -m "Update features"
git push

# Render/Vercel akan auto-deploy!
```

---

## Custom Domain (Opsional)

### Di Render:
Settings → Custom Domains → Add your domain

### Di Vercel:
Project Settings → Domains → Add

---

**Need help?** Lihat [DEPLOYMENT.md](file:///d:/JST%20Check/DEPLOYMENT.md) untuk panduan lengkap!
