# Nazim Motion Agency — Premium Personal Portfolio

A responsive, bright, editable static portfolio for MD Ruhul Amin Nazim. No server, paid API, build process, or framework is required.

## Open and edit
- Open index.html in a modern browser to view the site.
- Open editor.html (also linked in the footer) to change your photo, logo, name, bio, contact information, services, skills, portfolio, videos, FAQs, and genuine client reviews.
- Use Preview draft for a browser-local preview. If browser storage is full, export content.js and replace it manually.
- Download content.js and replace the existing file in this folder or repository. It is the only content file you need to change for normal edits.
- Draft changes remain in browser storage. The editor is not a server-backed CMS or secure admin area. It cannot overwrite files on your GitHub repository. Never enter secrets, passwords, or confidential client data.
- Large videos should be uploaded to assets/ or another authorized public host; enter their path or direct MP4/WebM URL. Use the external link field for YouTube watch pages. The sample 5-second silent video is an image-based motion preview, not a completed client commercial.
- For best results, replace the provisional profile image with your original high-resolution photo. The provisional portrait uses a CSS crop of the supplied old website screenshot. Once replaced, the editor switches automatically to normal image positioning. Review the prefilled business email and phone before publishing.
- No fake ratings, clients, campaign counts or results are included. Testimonials are hidden until genuine feedback is added.

## Publish free on GitHub Pages
1. Create a new public repository, for example nazim-portfolio-pro. Do not overwrite nazim-background-studio.
2. Extract the ZIP and upload all files and subfolders INSIDE nazim-portfolio-pro, retaining assets/.
3. Commit the files. Go to Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Open the site URL displayed in GitHub after deployment.
5. To update content later, use editor.html to export content.js, then upload the replacement file to the repository and commit. The live site updates after GitHub Pages deploys.

## Contact form
The project inquiry form validates required fields and prepares a message for WhatsApp or email. A client must confirm sending in their chosen messaging app. No message is stored in a backend or sent without their confirmation. The contact information comes from the provided portfolio reference and should be checked before publication.

## Files
index.html, styles.css, app.js — website
content.js — editable content and media references
editor.html, editor.css, editor.js — browser-local content editor
assets/ — supplied creative portfolio images and silent motion preview

The reference images came from the user's supplied or saved project files. Review ownership and permissions before making them public. All listed portfolio work is personal, practice or open-source work unless otherwise supplied and verified.

## Validation
JavaScript syntax, local asset references, and mock-DOM checks for the website and editor were tested. A full graphical browser end-to-end test was not available in the execution environment. Motion preview: H.264, 720×1280, 5 seconds, no audio.
