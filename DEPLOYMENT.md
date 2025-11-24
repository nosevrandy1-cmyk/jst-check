# JST Check Deployment Guide

## Option 1: Deploy to Render (Recommended - Gratis)

### Persiapan

1. **Buat akun di Render**
   - Kunjungi: https://render.com
   - Sign up dengan GitHub account Anda

2. **Upload project ke GitHub**
   ```bash
   # Inisialisasi Git (jika belum)
   cd "d:\JST Check"
   git init
   git add .
   git commit -m "Initial commit - JST Check"
   
   # Buat repository di GitHub, lalu:
   git remote add origin https://github.com/USERNAME/jst-check.git
   git branch -M main
   git push -u origin main
   ```

### Deploy ke Render

1. **Login ke Render Dashboard**
   - Buka https://dashboard.render.com

2. **Create New Web Service**
   - Klik "New +" → "Web Service"
   - Connect GitHub repository Anda
   - Pilih repository "jst-check"

3. **Configure Settings**
   ```
   Name: jst-check
   Environment: Node
   Build Command: npm install
   Start Command: npm start
   Plan: Free
   ```

4. **Environment Variables** (opsional)
   ```
   NODE_ENV=production
   PORT=3000
   ```

5. **Deploy!**
   - Klik "Create Web Service"
   - Tunggu proses deployment (5-10 menit)
   - URL live Anda: https://jst-check.onrender.com

---

## Option 2: Deploy to Vercel (Alternatif - Gratis)

### Persiapan

1. **Install Vercel CLI**
   ```powershell
   npm install -g vercel
   ```

2. **Login ke Vercel**
   ```powershell
   vercel login
   ```

### Deploy

```powershell
cd "d:\JST Check"

# Deploy
vercel

# Ikuti prompt:
# - Set up and deploy? Yes
# - Which scope? (pilih account Anda)
# - Link to existing project? No
# - Project name? jst-check
# - Directory? ./
# - Override settings? No

# Deploy to production
vercel --prod
```

**URL Live**: https://jst-check.vercel.app (atau URL yang diberikan Vercel)

---

## Option 3: Deploy to Railway (Alternatif)

### Langkah-langkah

1. **Buat akun di Railway**
   - Kunjungi: https://railway.app
   - Sign up dengan GitHub

2. **Create New Project**
   - Klik "New Project"
   - Pilih "Deploy from GitHub repo"
   - Pilih repository jst-check

3. **Configure**
   - Railway otomatis detect Node.js app
   - Tambahkan environment variables jika perlu

4. **Deploy**
   - Railway otomatis deploy
   - Generate domain: https://jst-check.up.railway.app

---

## Option 4: Deploy Manual ke VPS

### Jika Anda punya VPS sendiri (Ubuntu/Debian)

```bash
# 1. Install Node.js di server
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# 2. Upload files ke server
scp -r "d:\JST Check" user@your-server:/var/www/jst-check

# 3. SSH ke server
ssh user@your-server

# 4. Install dependencies
cd /var/www/jst-check
npm install

# 5. Install PM2
npm install -g pm2

# 6. Start aplikasi
pm2 start server/server.js --name jst-check
pm2 startup
pm2 save

# 7. Install Nginx (reverse proxy)
sudo apt-get install nginx

# 8. Configure Nginx
sudo nano /etc/nginx/sites-available/jst-check
```

**Nginx Configuration:**
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/jst-check /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Verifikasi Deployment

### Setelah deploy, test aplikasi:

1. **Buka URL live Anda**
2. **Test fitur-fitur:**
   - ✅ Background particles muncul
   - ✅ Bisa mengetik di editor
   - ✅ Klik "Periksa" berfungsi
   - ✅ Highlighting merah/kuning muncul
   - ✅ Suggestions dan Fix button bekerja

### Troubleshooting

**❌ API Error 404/500**
- Cek environment variables sudah benar
- Cek logs di platform dashboard
- Pastikan PORT environment variable tidak conflict

**❌ Static files tidak load**
- Untuk Vercel: Cek vercel.json configuration
- Untuk Render: Pastikan static files di-serve dengan benar

---

## Custom Domain (Opsional)

### Render
1. Dashboard → Settings → Custom Domains
2. Add domain: jst-check.yourdomain.com
3. Update DNS: CNAME → onrender.com

### Vercel
1. Dashboard → Project → Settings → Domains
2. Add domain
3. Configure DNS sesuai instruksi Vercel

---

## Monitoring

### Render Dashboard
- View logs real-time
- Monitor resource usage
- Auto-sleep setelah 15 menit tidak aktif (free plan)

### Vercel Dashboard
- Analytics
- Deployment logs
- Function logs (API routes)

---

## Recommendations

✅ **Terbaik untuk Production**: Render (free tier generous)  
✅ **Tercepat Deploy**: Vercel (serverless, instant)  
✅ **Full Control**: VPS dengan PM2 + Nginx  

**Pilih Render jika:**
- Butuh backend yang always-on
- Gratis dan mudah
- Dashboard yang bagus

**Pilih Vercel jika:**
- Butuh deployment super cepat
- Serverless architecture OK
- Banyak traffic burst

---

## Next Steps

1. **Pilih platform deployment** (Render recommended)
2. **Push code ke GitHub**
3. **Connect repository ke platform**
4. **Deploy!**
5. **Share URL Anda!** 🎉

Butuh bantuan deployment? Beri tahu saya platform mana yang Anda pilih!
