KHADIZA × JAHANGIR — ANNIVERSARY WEBSITE

QUICK START
1. Extract this ZIP.
2. Open index.html in Chrome (phone or laptop).
3. Tap “Add our photos” and select all your pictures (100+ is fine).
   The photo picker preview is local to that browser session.

MAKE THE PHOTOS PERMANENT (recommended before sharing)
The quick-start gallery uses temporary browser previews. To make a shareable site with your actual photos:
1. Create a folder named "photos" beside index.html.
2. Copy your photos into it and rename them 001.jpg, 002.jpg, 003.jpg, etc.
3. In index.html, find the line:
   <div id="gallery" class="gallery"><div class="empty">...
   Replace the whole contents inside that gallery div with image tiles, for example:
   <div class="photo"><img src="photos/001.jpg" alt="Our memory"><span class="num">Memory 1</span></div>
   Repeat for all photos. Use the actual file extensions (.jpg, .png, .webp).
4. Upload the folder (index.html + photos folder) to a static host such as Netlify Drop or GitHub Pages.
5. Share the resulting website URL with Khadiza.

CUSTOMIZE
- The proposal date is set to 12 December 2025 and anniversary edition to 12 December 2026.
- Edit the letter directly in index.html if you want to add personal memories, nicknames, or inside jokes.
- This site does not upload your photos anywhere. For public hosting, remember that anyone with the URL may be able to view photos.
