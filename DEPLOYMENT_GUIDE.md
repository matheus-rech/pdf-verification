# 🚀 Deployment Guide

## 📦 What to Deploy vs What to Keep Local

### ✅ REQUIRED for Production Deployment

**Main Application (Choose ONE):**
- `systematic-review-pdf-enhanced.html` ⭐ **RECOMMENDED** (56 KB)
  - Has auto-merge feature
  - Shows 15 columns by default
  - Best user experience

OR

- `systematic-review-pdf-fixed.html` (50 KB)
  - Original version
  - Stable, no auto-merge
  - Requires pre-merged files

**That's it!** Just ONE HTML file. Everything else is optional.

---

### 📚 OPTIONAL for Deployment

**Documentation (If you want help docs on your site):**
- `ENHANCED_VERSION_GUIDE.md` (7.2 KB) - User guide
- `DEMO_INSTRUCTIONS.md` (4.8 KB) - Quick start
- `debug_info.md` (4.6 KB) - Troubleshooting

**Example Data (If you want to provide sample data):**
- `lindeskog_complete.json` (85 KB) - Pre-merged example
- `file-x98.json` (18 KB) - Metadata example
- `extraction (2).json` (120 KB) - Chunks example
- `Lindeskog_2018.pdf` (464 KB) - Sample PDF

---

### ❌ DO NOT Deploy (Development Files)

**Testing Files:**
- `test_complete.html` (14 KB) - Test suite
- `test_mapping.html` (1.8 KB) - Mapping test
- `test_pdf_worker.html` (1.9 KB) - Worker test

**Python Scripts:**
- `validate_coordinates.py` (3.9 KB) - Validation script
- `merge_extraction_data.py` (3.0 KB) - Manual merge
- `create_correct_format.py` (2.1 KB) - File creator

**Development Documentation:**
- `CLAUDE.md` (4.4 KB) - Developer guide
- `VERIFICATION_REPORT.md` (6.3 KB) - Technical report
- `FINAL_STATUS.md` (4.9 KB) - Project status
- `SOLUTION_SUMMARY.md` (8.4 KB) - Solution details

**Duplicate/Old Files:**
- `merged_complete.json` (85 KB) - Duplicate of lindeskog_complete.json

---

## 🎯 Recommended Deployment Scenarios

### Scenario 1: Minimal Deployment (Recommended)
**Deploy only:**
```
systematic-review-pdf-enhanced.html
```

**Size:** 56 KB  
**Users:** Bring their own JSON + PDF files  
**Pros:** Tiny, fast, no example data needed  
**Cons:** No built-in examples

---

### Scenario 2: Deployment with Examples
**Deploy:**
```
systematic-review-pdf-enhanced.html
lindeskog_complete.json
file-x98.json
extraction (2).json
Lindeskog_2018.pdf
```

**Size:** ~700 KB  
**Users:** Can test with sample data immediately  
**Pros:** Complete demo included  
**Cons:** Slightly larger

---

### Scenario 3: Deployment with Documentation
**Deploy:**
```
systematic-review-pdf-enhanced.html
ENHANCED_VERSION_GUIDE.md
lindeskog_complete.json
Lindeskog_2018.pdf
```

**Size:** ~600 KB  
**Users:** Have app, guide, and demo data  
**Pros:** Self-service, minimal support needed  
**Cons:** Some file management needed

---

## 📁 Deployment Structure

### Option A: Single File (Simplest)
```
your-website/
└── pdf-verification.html  (renamed from systematic-review-pdf-enhanced.html)
```

Users access: `https://yoursite.com/pdf-verification.html`

---

### Option B: With Examples
```
your-website/
├── index.html  (renamed from systematic-review-pdf-enhanced.html)
├── examples/
│   ├── lindeskog_complete.json
│   ├── file-x98.json
│   ├── extraction (2).json
│   └── Lindeskog_2018.pdf
└── docs/
    └── guide.md  (renamed from ENHANCED_VERSION_GUIDE.md)
```

Users access: `https://yoursite.com/index.html`

---

### Option C: GitHub Pages / Static Hosting
```
repository/
├── index.html  (the enhanced app)
├── examples/
│   └── [example files]
├── docs/
│   └── [documentation]
└── README.md  (deployment instructions)
```

Deploy via GitHub Pages, Netlify, Vercel, etc.

---

## 🔒 Security Considerations

### Safe to Deploy ✅
- All HTML files are **client-side only**
- No server required
- No data transmitted to servers
- All processing happens in the browser
- No secrets, API keys, or credentials

### What's NOT in the Files ✅
- ❌ No backend code
- ❌ No database connections
- ❌ No API keys
- ❌ No user data storage
- ❌ No external dependencies (except PDF.js CDN)

### Privacy ✅
- All PDF processing happens locally
- No data leaves the user's browser
- No tracking or analytics (unless you add it)
- GDPR/HIPAA friendly (no data transmission)

---

## 🌐 Deployment Methods

### Method 1: Static File Host (Easiest)

**Services:**
- Netlify
- Vercel
- GitHub Pages
- AWS S3 + CloudFront
- Azure Static Web Apps

**Steps:**
1. Upload `systematic-review-pdf-enhanced.html`
2. Rename to `index.html` (optional)
3. Done!

**Cost:** Free (for most static hosts)

---

### Method 2: Your Own Server

**Requirements:**
- Web server (Apache, Nginx, etc.)
- Static file hosting enabled

**Steps:**
```bash
# Copy file to web root
cp systematic-review-pdf-enhanced.html /var/www/html/pdf-verification.html

# Set permissions
chmod 644 /var/www/html/pdf-verification.html
```

**Cost:** Included with existing server

---

### Method 3: CDN Distribution

**Services:**
- Cloudflare Pages
- AWS CloudFront
- Azure CDN

**Benefits:**
- Global distribution
- Fast loading worldwide
- DDoS protection

---

## 📊 File Size Analysis

### Production Files
```
systematic-review-pdf-enhanced.html    56 KB  (REQUIRED)
ENHANCED_VERSION_GUIDE.md               7 KB  (optional)
lindeskog_complete.json                85 KB  (optional example)
Lindeskog_2018.pdf                    464 KB  (optional example)
───────────────────────────────────────────────
TOTAL MINIMAL:                         56 KB
TOTAL WITH EXAMPLES:                  612 KB
```

### Development Files (DO NOT DEPLOY)
```
Test files:                            18 KB
Python scripts:                         9 KB
Dev documentation:                     28 KB
───────────────────────────────────────────────
TOTAL DEVELOPMENT:                     55 KB
```

---

## 🎯 Recommended Deployment

### For Most Users:

**Deploy:**
```
systematic-review-pdf-enhanced.html  (56 KB)
```

**Why:**
- Smallest footprint
- Users bring their own data
- No example data to maintain
- Fastest loading
- Most flexible

**Instructions for users:**
1. Go to the URL
2. Load their JSON files (auto-merge supported!)
3. Load their PDF
4. Verify extractions

---

### For Demo/Tutorial Sites:

**Deploy:**
```
systematic-review-pdf-enhanced.html     56 KB
ENHANCED_VERSION_GUIDE.md                7 KB
lindeskog_complete.json                 85 KB
file-x98.json                           18 KB
extraction (2).json                    120 KB
Lindeskog_2018.pdf                     464 KB
────────────────────────────────────────────────
TOTAL:                                 750 KB
```

**Why:**
- Users can test immediately
- Demo data included
- Full documentation
- Self-service learning

---

## 🔄 Updates and Maintenance

### What Might Need Updates:

**The HTML file:**
- Bug fixes
- New features
- UI improvements
- PDF.js version updates

**Documentation:**
- User feedback
- New examples
- Clarifications

**Example data:**
- Better examples
- More diverse studies
- Different formats

### What Never Needs Updates:

- PDF.js is loaded from CDN (always latest)
- No dependencies to maintain
- No server-side code
- No database migrations

---

## 📝 Deployment Checklist

### Pre-Deployment
- [ ] Choose deployment method
- [ ] Decide on minimal vs full deployment
- [ ] Test HTML file in clean browser
- [ ] Verify PDF.js CDN is accessible
- [ ] Check file sizes meet hosting limits

### During Deployment
- [ ] Upload chosen files
- [ ] Set correct MIME types (if needed)
- [ ] Test from external network
- [ ] Verify mobile/tablet compatibility
- [ ] Check CORS settings (if serving examples)

### Post-Deployment
- [ ] Test with real user data
- [ ] Monitor browser console for errors
- [ ] Collect user feedback
- [ ] Document any issues
- [ ] Plan for updates

---

## 💡 Pro Tips

### Tip 1: Rename for SEO
```
systematic-review-pdf-enhanced.html
→ pdf-verification.html
→ research-verification.html
→ study-validator.html
```

### Tip 2: Add Landing Page
Create `index.html` that links to the app:
```html
<!DOCTYPE html>
<html>
<head><title>PDF Verification Tool</title></head>
<body>
  <h1>Systematic Review PDF Verification</h1>
  <p>Verify AI-extracted data against source PDFs</p>
  <a href="systematic-review-pdf-enhanced.html">Launch App</a>
  <a href="ENHANCED_VERSION_GUIDE.md">Read Guide</a>
</body>
</html>
```

### Tip 3: Add Analytics (Optional)
Insert Google Analytics or similar before `</head>`:
```html
<!-- Google Analytics -->
<script async src="..."></script>
```

### Tip 4: Custom Branding
Update the header in the HTML:
```html
<div class="header">
  <h1>📊 [Your Organization] PDF Verification</h1>
  <p>Click cells to highlight source in PDF</p>
</div>
```

---

## 🆘 Common Deployment Issues

### Issue: "PDF.js not loading"
**Cause:** Firewall blocking CDN  
**Fix:** Check PDF.js CDN is accessible from deployment location

### Issue: "Files won't load"
**Cause:** CORS restrictions  
**Fix:** Serve from same origin or enable CORS headers

### Issue: "Slow loading"
**Cause:** Large example PDFs  
**Fix:** Use minimal deployment or compress PDFs

### Issue: "Mobile not working"
**Cause:** Viewport settings  
**Fix:** Already handled in the app, check browser compatibility

---

## ✅ Final Recommendation

**For production deployment:**

**Deploy ONLY:**
```
systematic-review-pdf-enhanced.html
```

**Optional extras:**
```
ENHANCED_VERSION_GUIDE.md  (if you want help docs)
lindeskog_complete.json    (if you want demo data)
Lindeskog_2018.pdf          (if you want demo data)
```

**DO NOT deploy:**
- Test files (test_*.html)
- Python scripts (*.py)
- Developer documentation (CLAUDE.md, etc.)
- Duplicate files

**Total deployment size:** 56 KB - 750 KB (depending on options)

This keeps your deployment clean, fast, and maintainable! 🚀