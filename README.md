# Universal Bookmark Exporter V1.0 — Ultimate
Local Manifest V3 extension for Chrome and Edge desktop. No dependencies or server.
## Windows 11 installation
1. Extract ZIP to a permanent folder.
2. Open chrome://extensions or edge://extensions.
3. Enable Developer mode. Click Load unpacked and select the extracted folder containing manifest.json.
4. Click the extension icon (pin it if necessary). The manager opens in a new tab.
## Usage
Search by title, URL, folder or category; filter by folder or exact duplicate URL. Export filtered rows to XLSX, CSV, JSON or Netscape HTML. Full JSON backup preserves the original browser tree metadata. Import HTML or JSON exported by this extension into a new folder; never overwrites existing bookmarks. Edit or delete individual bookmarks with confirmation. Select one row and check its link with explicit host permission. Toggle theme.
## Limits
Import supports HTTP(S) only and rejects a file containing unsupported URLs. Browser API does not restore original IDs or dates. Filtered exports reconstruct folders from display paths, so folder names containing ` / ` may be ambiguous; full JSON backup preserves the actual tree. HTML excludes non-HTTP(S) links and empty folders. Duplicate detection uses exact URL strings. Link checking uses HEAD, not GET, and may be inconclusive. No bulk deletion, no external AI. XLSX uses a dependency-free minimal OOXML writer instead of SheetJS. Very large libraries may render slowly. Browser integration and Windows installation must be tested manually; automated tests cover pure functions only.
## Tests
Install Node.js 22 or newer; run `npm test`. See TESTING.md for manual checks.
