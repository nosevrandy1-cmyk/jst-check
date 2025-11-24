# Node.js Troubleshooting

## Issue: Node.js tidak terdeteksi setelah install

### Solusi 1: Restart Terminal (PENTING!)

**Anda HARUS restart PowerShell/Terminal setelah install Node.js!**

1. **Tutup SEMUA window PowerShell/Terminal yang terbuka**
2. **Tutup VSCode juga** (jika menggunakan integrated terminal)
3. **Buka PowerShell BARU**
4. Test lagi:
   ```powershell
   node --version
   npm --version
   ```

### Solusi 2: Check PATH Environment Variable

1. Tekan `Win + R`
2. Ketik: `sysdm.cpl` → Enter
3. Tab **Advanced** → **Environment Variables**
4. Di **System variables**, cari **Path**
5. Pastikan ada entries:
   ```
   C:\Program Files\nodejs\
   C:\Users\ACER\AppData\Roaming\npm
   ```
6. Jika tidak ada, **Add** kedua path tersebut
7. **OK** → **OK** → Restart terminal

### Solusi 3: Reinstall Node.js

Jika masih belum berhasil:

1. **Uninstall Node.js**:
   - Settings → Apps → Node.js → Uninstall
   
2. **Download ulang** dari https://nodejs.org/
   
3. **Install lagi**, pastikan:
   - ✅ Centang "Add to PATH"
   - ✅ Install **Chocolatey** jika diminta
   
4. **Restart komputer** (untuk memastikan PATH ter-update)

### Solusi 4: Gunakan Full Path (Sementara)

Jika Node.js terinstall tapi PATH belum ter-update:

```powershell
# Check apakah node.exe ada
Test-Path "C:\Program Files\nodejs\node.exe"

# Jika TRUE, gunakan full path:
cd "d:\JST Check\server"

# Install dependencies
& "C:\Program Files\nodejs\npm.cmd" install

# Start server
& "C:\Program Files\nodejs\node.exe" server.js
```

### Verifikasi Instalasi

Setelah restart terminal, test:

```powershell
node --version
# Expected: v18.x.x atau v20.x.x

npm --version  
# Expected: 9.x.x atau 10.x.x
```

Jika muncul versi number → **Berhasil!** ✅

---

## Setelah Node.js Terdeteksi

Lanjut ke install dependencies dan start server:

```powershell
cd "d:\JST Check\server"
npm install
npm start
```

Buka browser: http://localhost:3000
