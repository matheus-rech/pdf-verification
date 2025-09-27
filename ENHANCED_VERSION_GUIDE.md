# 🚀 Enhanced PDF Verification App - User Guide

## 🆕 What's New in the Enhanced Version?

### 1. **Auto-Merge Feature** 🔗
The app now automatically detects and merges separate metadata and chunks files!

**Before (Manual):**
- Load metadata file → No highlights
- Manually merge files with Python script
- Load merged file

**Now (Automatic):**
- Select BOTH files at once (Ctrl/Cmd + Click)
- App detects and merges automatically
- Shows alert confirming merge
- Works immediately!

### 2. **More Columns by Default** 📊
- Shows up to **15 important columns** (was 5)
- Prioritizes fields with verification data
- Better overview of extracted data

### 3. **Smart File Detection** 🧠
The app automatically recognizes:
- ✅ Complete files (metadata + chunks)
- ✅ Metadata-only files
- ✅ Chunks-only files
- ⚠️ Warns if files are incomplete

---

## 📖 How to Use

### Option 1: Load Merged File (Simplest)
```
1. Open: systematic-review-pdf-enhanced.html
2. Load: lindeskog_complete.json
3. Load: Lindeskog_2018.pdf
4. Click cells to verify!
```

### Option 2: Auto-Merge Separate Files (New!)
```
1. Open: systematic-review-pdf-enhanced.html
2. Click "📁 Load JSONs"
3. Select BOTH files:
   - file-x98.json (metadata)
   - extraction (2).json (chunks)
   Hold Cmd/Ctrl to select multiple
4. Click "Open"
5. You'll see: "✅ Auto-merged: file-x98.json + extraction (2).json"
6. Load: Lindeskog_2018.pdf
7. Click cells to verify!
```

### Option 3: Multiple Studies at Once
```
1. Select multiple complete files
2. App loads all as separate studies
3. Compare across studies in the same table
```

---

## 🔍 File Type Detection

### Complete File ✅
**Has:** `metadata` or `extraction` + `chunks`
**Action:** Load as-is
**Example:** `lindeskog_complete.json`

### Metadata File 📋
**Has:** `metadata` or `extraction` (no chunks)
**Action:** Wait for chunks file to merge
**Example:** `file-x98.json`

### Chunks File 📦
**Has:** `chunks` (no metadata/extraction)
**Action:** Wait for metadata file to merge
**Example:** `extraction (2).json`

---

## 🎯 Enhanced Column Display

### Default Columns (Shown Automatically)
The app now shows up to 15 columns from these categories:

**Citation** (5-7 columns)
- authors
- year
- title
- journal
- doi
- country
- centers

**Study Population** (3-4 columns)
- total_n
- age_median
- sex distribution
- nihss_gcs

**Interventions** (2-3 columns)
- surgical_types
- timing
- technique

**Imaging** (2-3 columns)
- vascular_territory
- edema_dynamics
- brainstem_involvement

**Outcomes** (2-4 columns)
- arm_label
- sample_size
- predictors

### Custom Columns
Click "⚙️ Columns" to:
- Select specific fields
- Show/hide sections
- See all available columns

---

## ⚙️ Auto-Merge Details

### How It Works

1. **Detection Phase**
   ```javascript
   File 1: Has metadata ✓, Has chunks ✗ → Metadata file
   File 2: Has metadata ✗, Has chunks ✓ → Chunks file
   Result: Auto-merge eligible!
   ```

2. **Merge Phase**
   ```javascript
   Merged = {
     metadata: file1.metadata,
     chunks: file2.chunks
   }
   ```

3. **Validation Phase**
   - Checks all chunk_references
   - Validates chunk IDs exist
   - Reports statistics

### What You'll See

**Success Message:**
```
✅ Auto-merged:
• file-x98.json
• extraction (2).json

Created combined study with 84 chunks!
```

**Warning Message (if incomplete):**
```
⚠️ Warning: file-x98.json appears incomplete.

For full verification, you need both:
• Metadata file (with chunk_references)
• Chunks file (with grounding coordinates)
```

---

## 🆚 Comparison: Original vs Enhanced

| Feature | Original | Enhanced |
|---------|----------|----------|
| **File Loading** | Single/Multiple | Single/Multiple |
| **Auto-Merge** | ❌ No | ✅ Yes |
| **Default Columns** | 5 | 15 |
| **Merge Detection** | ❌ No | ✅ Automatic |
| **File Type Detection** | ❌ No | ✅ Smart detection |
| **Warnings** | Generic | Specific |
| **Column Selection** | Manual | Smart defaults |

---

## 📊 Example Workflow

### Scenario: New Extraction from AI System

Your AI extraction system outputs two files:
- `study_metadata.json` - Structured data with chunk_references
- `study_chunks.json` - Text chunks with PDF coordinates

**Old Way (Manual):**
1. Open Python/terminal
2. Run merge script
3. Save merged file
4. Load merged file in app
5. Load PDF
6. Verify

**New Way (Automatic):**
1. Select both files in file picker
2. Load PDF
3. Verify

**Time saved:** ~2-3 minutes per study!

---

## 🐛 Troubleshooting

### "No source verification available"

**Possible causes:**
1. Files not merged properly
   - **Fix:** Reload both files together
2. Empty field (no data)
   - **Fix:** Normal - fields like `pmid` might be empty
3. Field has no chunk_references
   - **Fix:** Some fields aren't extracted, this is normal

### "Warning: File appears incomplete"

**Cause:** You loaded a metadata-only or chunks-only file without its pair

**Fix:** 
- Load both files together, OR
- Use the pre-merged `lindeskog_complete.json`

### Cells not clickable

**Check:**
1. Browser console (F12) → Run: `sourceMapping.size`
2. Should show 55+ mappings
3. If 0 → Files didn't merge correctly

---

## 💡 Pro Tips

### Tip 1: Load Multiple Studies
```
Select files:
  study1_complete.json
  study2_complete.json
  study3_complete.json
  
Result: Compare 3 studies side-by-side!
```

### Tip 2: Quick Column Selection
```
1. Load data
2. Click "⚙️ Columns"
3. Click "Select All" to see everything
4. Uncheck what you don't need
```

### Tip 3: Export Merged Data
```
After auto-merge:
1. Check the data looks good
2. Click "💾 Export"
3. You get a CSV with verification status!
```

### Tip 4: Batch Processing
```
For multiple studies:
1. Pair up your files (metadata1 + chunks1, metadata2 + chunks2, etc.)
2. Select all pairs at once
3. App merges each pair automatically
4. Load all PDFs one by one for verification
```

---

## 🎓 Understanding the Merge

### What Gets Merged?

**Metadata Structure:**
```json
{
  "citation": {
    "title": {
      "value": "Study Title",
      "chunk_references": ["chunk-abc-123"]
    }
  }
}
```

**Chunks Structure:**
```json
{
  "chunks": [
    {
      "chunk_id": "chunk-abc-123",
      "text": "Study Title",
      "grounding": [{
        "page": 0,
        "box": {"l": 0.1, "t": 0.2, "r": 0.9, "b": 0.3}
      }]
    }
  ]
}
```

**Merged Result:**
```
Table Cell: "Study Title"
  ↓ (uses chunk_references)
Chunk: "chunk-abc-123"
  ↓ (finds in chunks array)
Grounding: page 0, box coordinates
  ↓ (displays on PDF)
Red Highlight: Shows on PDF at exact location!
```

---

## 🔗 Files You Need

### For Enhanced App:
- `systematic-review-pdf-enhanced.html` - The enhanced application
- `lindeskog_complete.json` - Pre-merged example (optional)
- `Lindeskog_2018.pdf` - Example PDF

### For Auto-Merge Testing:
- `file-x98.json` - Metadata file
- `extraction (2).json` - Chunks file
- `Lindeskog_2018.pdf` - PDF

### Both methods work perfectly!

---

## ✅ Summary

The enhanced version makes PDF verification **faster and easier** by:

1. ✅ **Eliminating manual merge step**
2. ✅ **Showing more relevant columns**
3. ✅ **Detecting file types automatically**
4. ✅ **Providing clear feedback**
5. ✅ **Supporting batch processing**

**Just select your files and go!** 🚀