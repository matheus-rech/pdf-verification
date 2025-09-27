# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Application Overview

This is a standalone HTML application for systematic review PDF verification. It allows researchers to:
1. Load JSON extraction files containing study data
2. Load corresponding PDF files
3. Click on extracted data cells to highlight their source location in the PDF
4. Verify extraction quality with visual confirmation
5. Export consolidated data to CSV

**Two versions available:**
- `systematic-review-pdf-fixed.html` - Original stable version
- `systematic-review-pdf-enhanced.html` - **Enhanced with auto-merge feature** ⭐

## Architecture

**Single-File Application**
- Self-contained HTML file with embedded CSS and JavaScript
- No build process required - open directly in a browser
- Uses CDN-hosted libraries (PDF.js 3.11.174)

**Core Components**
- **Left Panel**: Interactive data table showing extracted study information
- **Right Panel**: PDF viewer with text selection and highlighting
- **Modal Dialogs**: Column selection and verification reports

**Key Libraries**
- PDF.js (3.11.174): PDF rendering and text extraction
- Native JavaScript: No frameworks/dependencies

## Data Format

**Input JSON Structure**
```json
{
  "extraction": { /* nested study data */ },
  "chunks": [
    {
      "chunk_id": "string",
      "text": "extracted text",
      "grounding": [
        {
          "page": 0,
          "box": {"l": 0.1, "t": 0.2, "r": 0.9, "b": 0.3}
        }
      ]
    }
  ]
}
```

**Key Features**
- Chunks contain grounding coordinates (relative: 0-1 scale)
- Box format: `l` (left), `t` (top), `r` (right), `b` (bottom)
- Page numbers are 0-indexed in data, 1-indexed in UI

## Common Development Tasks

**Testing the Application**

*Original Version:*
1. Open `systematic-review-pdf-fixed.html` in a modern browser
2. Load pre-merged JSON file (e.g., `lindeskog_complete.json`)
3. Load corresponding PDF
4. Click cells with green indicators to see source highlights

*Enhanced Version (Recommended):*
1. Open `systematic-review-pdf-enhanced.html` in a modern browser
2. Select BOTH files at once (Cmd/Ctrl + Click):
   - Metadata file (e.g., `file-x98.json`)
   - Chunks file (e.g., `extraction (2).json`)
3. App auto-merges and shows confirmation
4. Load corresponding PDF
5. Click cells with green indicators to see source highlights

**Auto-Merge Feature:**
- Automatically detects metadata-only and chunks-only files
- Merges them on-the-fly without manual intervention
- Shows up to 15 important columns by default (vs 5 in original)
- Provides clear feedback and warnings

**Modifying the UI**
- CSS styles: Lines 18-594
- Table structure: `updateDisplay()` function (lines 939-988)
- PDF viewer: Lines 1016-1264

**Adding New Features**
- Data processing: Functions in lines 786-901
- Column management: Lines 1267-1319
- Export functionality: Lines 1388-1421

## Important Technical Details

**PDF.js Configuration**
- Worker path must be set immediately: Line 14
- Text layer rendering: Lines 1111-1137
- Uses PDF.js 3.x API (not 2.x)
- cMapUrl and standardFontDataUrl intentionally omitted (not available on CDN)
- Works perfectly for standard Latin-based PDFs
- For CJK (Chinese/Japanese/Korean) PDFs, would need to host those files separately

**Coordinate System**
- PDF grounding uses relative coordinates (0.0-1.0)
- Conversion to pixels happens in `drawHighlights()` at lines 1240-1244
- Must account for viewport scale and dimensions

**Performance Considerations**
- Text layer opacity set to 0.2 for visibility (line 310)
- Page rendering uses queueing system to prevent conflicts
- Highlights redrawn on zoom/page change

**Data Mapping**
Two strategies for linking data to PDF sources:
1. `mapChunkReferences()`: Uses explicit `chunk_references` arrays
2. `mapByTextMatching()`: Fuzzy text matching as fallback

## Browser Compatibility

- Requires modern browser with ES6 support
- PDF.js requires Web Workers support
- Tested on Chrome 90+, Firefox 88+, Safari 14+

## Debugging Tips

**PDF Not Loading**
- Check browser console for worker errors
- Verify PDF.js CDN URLs are accessible
- Ensure PDF file is valid and not corrupted

**Highlights Not Appearing**
- Verify chunks contain `grounding` arrays
- Check coordinate values are between 0-1
- Inspect `sourceMapping` in console

**Text Layer Issues**
- CSS variable `--scale-factor` must be set (line 1118)
- Viewport must match canvas dimensions
- Use `textContentSource` parameter (line 1126)