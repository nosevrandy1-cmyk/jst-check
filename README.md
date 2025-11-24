# JST Check - Indonesian Typo Checker

A professional web-based application for checking Indonesian text against KBBI (Kamus Besar Bahasa Indonesia) with real-time typo detection, foreign word highlighting, and integrated document editing via OnlyOffice.

## Features

- 🔍 **Real-time Typo Detection** - Instant highlighting of typos and non-KBBI words
- 🌍 **Foreign Word Detection** - Automatic detection and italicization of non-Indonesian words
- 📝 **Live Preview** - Integrated OnlyOffice document editor
- 🎨 **Interactive UI** - Beautiful Google Antigravity-style background
- ✅ **Smart Suggestions** - Fix typos with one click
- 📄 **Custom Paper Sizes** - F4 paper with configurable margins (Portrait/Landscape)
- 🚀 **Production Ready** - Optimized for deployment

## Highlighting System

- 🔴 **Red** - Typos and words not in KBBI
- 🟡 **Yellow** - Foreign/non-Indonesian words
- 🟢 **Green** - Successfully fixed words

## Installation

### Prerequisites

- Node.js 16+ installed
- OnlyOffice Document Server (optional, for advanced features)

### Setup

1. Clone the repository:
   ```bash
   cd "d:\JST Check"
   ```

2. Install dependencies:
   ```bash
   cd server
   npm install
   ```

3. Configure environment:
   ```bash
   cp .env.example .env
   # Edit .env with your settings
   ```

4. Start the server:
   ```bash
   npm start
   ```

5. Open your browser:
   ```
   http://localhost:3000
   ```

## Configuration

### Paper Sizes

Default configurations available:
- **F4 Portrait**: Left margin 3cm, others 2cm
- **F4 Landscape**: Top margin 3cm, others 2cm

### OnlyOffice Integration

For full OnlyOffice integration:
1. Install OnlyOffice Document Server via Docker
2. Update `ONLYOFFICE_SERVER_URL` in `.env`
3. Set JWT secret for security

Without OnlyOffice server, the app uses a simplified editor mode.

## Usage

1. **Create/Open Document** - Start with a new document or upload existing
2. **Type or Paste Text** - Text is analyzed in real-time
3. **Review Highlights** - Check red (typos) and yellow (foreign words)
4. **Apply Fixes** - Click "Fix" to apply suggestions or "Valid" to mark as correct
5. **Export** - Download your corrected document

## Deployment

### Vercel
```bash
npm run build
vercel deploy
```

### Heroku
```bash
git push heroku main
```

### VPS/Custom Server
```bash
npm run build
pm2 start server/server.js
```

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Backend**: Node.js, Express.js
- **Editor**: OnlyOffice Document Editor API
- **Dictionary**: Local KBBI database
- **Deployment**: Compatible with Vercel, Heroku, VPS

## License

MIT License - Free for personal and commercial use

## Support

For issues or questions, please open an issue on GitHub.
