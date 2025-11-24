# JST Check - Setup Guide

## Quick Start (5 Minutes)

### Step 1: Install Node.js

**Download Node.js**: https://nodejs.org/

- Download the **LTS version** (recommended)
- Run the installer
- Follow the installation wizard
- Restart your terminal/PowerShell after installation

**Verify Installation:**
```powershell
node --version
npm --version
```

You should see version numbers (e.g., `v18.17.0` and `9.6.7`)

---

### Step 2: Install Dependencies

```powershell
# Navigate to server directory
cd "d:\JST Check\server"

# Install all required packages
npm install
```

This will install:
- express (web server)
- cors (cross-origin support)
- dotenv (environment variables)
- natural (NLP processing)
- string-similarity (suggestion algorithm)
- And more...

---

### Step 3: Start the Server

```powershell
# Make sure you're in the server directory
cd "d:\JST Check\server"

# Start the application
npm start
```

You should see:
```
🚀 JST Check server running on http://localhost:3000
📝 Open your browser to start checking Indonesian text!
```

---

### Step 4: Open in Browser

1. Open your web browser
2. Navigate to: **http://localhost:3000**
3. You should see the JST Check application with the interactive background!

---

## Testing the Application

### Quick Test

1. **Type some text** in the editor:
   ```
   Ini adalah teks dengan kesalaahn dan foreign words
   ```

2. **Click "Periksa"** button

3. **Observe**:
   - "kesalaahn" should be highlighted in **red** (typo)
   - "foreign" and "words" should be highlighted in **yellow** (foreign words)

4. **Click a suggestion** to fix
   - The word should turn **green** and fade out

---

## Configuration

### Environment Variables

Copy `.env.example` to `.env` (optional):
```powershell
Copy-Item .env.example .env
```

Edit `.env` to customize:
```env
PORT=3000                    # Change server port
NODE_ENV=development         # development or production
USE_LOCAL_DICTIONARY=true    # Use local KBBI database
```

### Paper Settings

- Access via "Pengaturan" button in the UI
- Configure paper size (F4/A4)
- Adjust margins (Portrait: Left 3cm, others 2cm)
- Enable/disable auto-check

---

## Development Mode

For development with auto-restart on file changes:

```powershell
# Install nodemon globally (one-time)
npm install -g nodemon

# Run in development mode
npm run dev
```

---

## Production Deployment

### Local Production

```powershell
# Set environment to production
$env:NODE_ENV="production"

# Start server
npm start
```

### Using PM2 (Recommended for VPS)

```powershell
# Install PM2 globally
npm install -g pm2

# Start with PM2
cd "d:\JST Check"
pm2 start server/server.js --name jst-check

# Setup auto-restart on system boot
pm2 startup
pm2 save
```

### Deploy to Vercel

```powershell
# Install Vercel CLI
npm install -g vercel

# Deploy
cd "d:\JST Check"
vercel
```

---

## Troubleshooting

### ❌ "npm is not recognized"

**Problem**: Node.js is not installed or not in PATH

**Solution**:
1. Download and install Node.js from https://nodejs.org/
2. Restart your terminal/PowerShell
3. Verify: `node --version`

---

### ❌ "Port 3000 is already in use"

**Problem**: Another application is using port 3000

**Solution 1** - Change the port:
```powershell
# Set a different port
$env:PORT=3001
npm start
```

**Solution 2** - Kill the process:
```powershell
# Find process on port 3000
netstat -ano | findstr :3000

# Kill process (replace PID with actual number)
taskkill /PID <PID> /F
```

---

### ❌ Module not found errors

**Problem**: Dependencies not installed

**Solution**:
```powershell
cd "d:\JST Check\server"
rm -r node_modules
rm package-lock.json
npm install
```

---

### ❌ CORS errors in browser

**Problem**: Frontend can't connect to backend

**Solution**: Make sure:
1. Server is running on http://localhost:3000
2. You're accessing the app from the same URL
3. Check browser console for specific errors

---

### ❌ Highlighting not working

**Solutions**:
1. Check server is running: `http://localhost:3000/api/health`
2. Open browser console (F12) for errors
3. Click "Periksa" button to manually trigger check
4. Ensure text contains actual words (not just spaces)

---

## File Structure Reference

```
d:\JST Check\
│
├── index.html              # Main UI - open in browser
├── README.md               # Project overview
├── SETUP.md               # This file
│
├── css/
│   ├── styles.css         # Main application styles
│   └── particles.css      # Background animation
│
├── js/
│   ├── app.js            # Main application logic
│   ├── particles.js      # Interactive background
│   └── typoChecker.js    # Typo checking module
│
└── server/
    ├── package.json       # Dependencies list
    ├── server.js         # Express server (start here)
    │
    ├── routes/
    │   └── api.js        # API endpoints
    │
    ├── services/
    │   ├── kbbiService.js    # KBBI validation
    │   └── typoDetector.js   # Typo detection
    │
    └── data/
        └── kbbi-words.json   # Indonesian words
```

---

## Support & Enhancement

### Expand the KBBI Database

Edit `server/data/kbbi-words.json` to add more Indonesian words:

```json
{
  "words": [
    "kata1",
    "kata2",
    "tambah_kata_baru_disini"
  ]
}
```

Restart the server after editing.

### Customize Highlighting Colors

Edit `css/styles.css`:

```css
.highlight-red {
    background: rgba(239, 68, 68, 0.2);  /* Change red highlight */
}

.highlight-yellow {
    background: rgba(245, 158, 11, 0.2); /* Change yellow highlight */
}
```

---

## Next Steps

✅ Install Node.js  
✅ Run `npm install`  
✅ Start with `npm start`  
✅ Open http://localhost:3000  
✅ Test with sample text  
✅ Configure settings as needed  
✅ Deploy to production when ready  

---

**Need Help?** Check the [README.md](file:///d:/JST%20Check/README.md) for more details!
