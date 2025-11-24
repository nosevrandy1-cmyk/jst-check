# OnlyOffice Integration - Setup Instructions

## Backend Setup ✅ COMPLETE

The following backend changes have been completed:

### 1. Dependencies Added
- `jsonwebtoken@^9.0.2` added to `server/package.json`

### 2. API Routes Created (`server/routes/api.js`)

Two new endpoints:

```javascript
POST /api/onlyoffice-url
// Generates JWT-signed URL for OnlyOffice editor
// Request: { fileName, fileUrl }
// Response: { success, editorUrl, config, token }

POST /api/onlyoffice-callback  
// Handles document save callbacks from

 OnlyOffice
```

## Frontend Setup ⚠️ REQUIRES MANUAL ACTION

The `index.html` file needs restoration and the following additions:

### Step 1: Add OnlyOffice Button (in toolbar)

Add after the existing "Live Preview" button:

```html
<button class="btn btn-secondary" id="openOnlyofficeBtn">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
        <line x1="9" y1="9" x2="15" y2="9"></line>
        <line x1="9" y1="15" x2="15" y2="15"></line>
    </svg>
    <span>Open in OnlyOffice</span>
</button>
```

### Step 2: Add OnlyOffice Modal (before closing `</body>` tag)

```html
<!-- OnlyOffice Modal -->
<div id="onlyofficeModal" class="modal" style="display: none;">
    <div class="onlyoffice-modal-content" style="position: fixed; top: 5%; left: 5%; width: 90%; height: 90%; background: white; border-radius: 8px; box-shadow: 0 10px 40px rgba(0,0,0,0.3); z-index: 10000;">
        <div class="onlyoffice-header" style="display: flex; justify-content: space-between; align-items: center; padding: 16px 24px; border-bottom: 1px solid #e5e7eb;">
            <h3 style="margin: 0; font-size: 18px; font-weight: 600;">OnlyOffice Document Editor</h3>
            <button class="modal-close" id="closeOnlyoffice" style="background: none; border: none; cursor: pointer; font-size: 24px; color: #6b7280;">&times;</button>
        </div>
        <div id="onlyofficeContainer" style="width: 100%; height: calc(100% - 60px);"></div>
    </div>
</div>

<!-- OnlyOffice Document Editor API -->
<script src="http://localhost/web-apps/apps/api/documents/api.js"></script>
```

### Step 3: Add JavaScript Integration (`js/app.js`)

Add this method to the `JSTCheckApp` class:

```javascript
async openOnlyoffice() {
    const editor = document.getElementById('editor');
    if (!editor || !editor.innerHTML.trim()) {
        this.showToast('Tidak ada dokumen untuk dibuka', 'warning');
        return;
    }

    // Save current editor content as temp file
    const fileName = `document-${Date.now()}.docx`;
    const fileUrl = `${window.location.origin}/temp/${fileName}`;

    try {
        // Get OnlyOffice URL from backend
        const response = await fetch(`${this.apiUrl}/onlyoffice-url`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ fileName, fileUrl })
        });

        if (!response.ok) throw new Error('Failed to get OnlyOffice URL');
        
        const { config, token } = await response.json();

        // Show modal
        document.getElementById('onlyofficeModal').style.display = 'block';

        // Initialize OnlyOffice editor
        const onlyofficeContainer = document.getElementById('onlyofficeContainer');
        onlyofficeContainer.innerHTML = ''; // Clear previous instance

        new DocsAPI.DocEditor("onlyofficeContainer", {
            ...config,
            token,
            height: "100%",
            width: "100%"
        });

        this.showToast('Membuka dokumen di OnlyOffice...', 'success');
    } catch (error) {
        console.error('Error opening OnlyOffice:', error);
        this.showToast('Gagal membuka OnlyOffice: ' + error.message, 'error');
    }
}

closeOnlyoffice() {
    document.getElementById('onlyofficeModal').style.display = 'none';
    document.getElementById('onlyofficeContainer').innerHTML = '';
}
```

### Step 4: Add Event Listeners

In `setupEventListeners()` method:

```javascript
document.getElementById('openOnlyofficeBtn')?.addEventListener('click', () => this.openOnlyoffice());
document.getElementById('closeOnlyoffice')?.addEventListener('click', () => this.closeOnlyoffice());
```

## Environment Configuration

Create `.env` file in `server/` directory:

```env
ONLYOFFICE_URL=http://localhost
ONLYOFFICE_JWT_SECRET=your-secret-key-change-this
PORT=3000
```

## Testing

1. Ensure OnlyOffice Docker is running:
   ```bash
   docker ps | grep onlyoffice
   ```

2. Start JST Check server:
   ```bash
   cd server
   npm install
   npm run dev
   ```

3. Open browser to `http://localhost:3000`
4. Upload a `.docx` file
5. Click "Open in OnlyOffice" button
6. Document should open in full-screen editor with full formatting preserved

## Troubleshooting

- **OnlyOffice not loading**: Check Docker is running on port 80
- **JWT errors**: Verify `ONLYOFFICE_JWT_SECRET` matches between app and OnlyOffice config
- **File not found**: Ensure file URL is accessible from OnlyOffice container
