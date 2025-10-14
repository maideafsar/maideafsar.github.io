Reusable site header

This repository adds a simple, reusable website header component you can include on multiple pages.

Files added:
- header.html - The header markup (logo + nav). Place a placeholder like <div data-header></div> where you want the header injected.
- assets/css/header.css - Styles for the header (dark background #222, white text). Uses CSS variables for easy customization.
- assets/js/header.js - Small JS loader that fetches `/header.html` and injects it into elements with `data-header`. Also loads the CSS if not already present.

Usage (JavaScript fetch):

1. Add the placeholder to your page (for example, at the top of `index.html`):

<div data-header></div>
<script src="/assets/js/header.js" defer></script>

2. The script fetches `/header.html` and injects it. Ensure your server serves these files from the site root.

Usage (PHP include):

If your pages are served via PHP, you can include the header directly server-side for better performance. Example in `header-include.php` or any page:

<?php include __DIR__ . '/header.html'; ?>

Customization:
- Edit CSS variables at the top of `assets/css/header.css` to change colors, spacing, and sizes.
- Edit `header.html` to change link targets, logo text, or structure.

Notes:
- This header intentionally omits a mobile/hamburger menu as requested. On small screens the nav wraps.
- The JavaScript loader uses fetch and expects the files to be accessible at `/header.html` and `/assets/css/header.css`.
