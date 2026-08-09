ASSETS — 06-Functional-Email-Ad
================================

This folder is reserved for production image assets.

HERO IMAGE
----------
Filename:    hero.jpg (or hero.png)
Dimensions:  600 x 220px
             (or 1200 x 440px at 2x for retina displays, displayed at 600 x 220)
Format:      JPEG or PNG
Hosting:     Must be served over HTTPS
Alt text:    Nexora Digital — Premium digital solutions for modern businesses

In the current index.html, the hero image src points to a public HTTPS
placeholder (placehold.co). Replace this with the actual hosted image URL
before sending the email in production.

IMPORTANT: Email clients cannot load images from relative paths (e.g. ./assets/hero.jpg).
All image src values must be absolute HTTPS URLs pointing to a publicly
accessible hosted file.

PRODUCTION DEPLOYMENT
---------------------
1. Upload hero.jpg to your hosting or CDN (e.g. AWS S3, Cloudinary, or similar).
2. Copy the full HTTPS URL of the uploaded image.
3. Replace the placehold.co src in index.html with the production URL.
4. Test that the image loads in a browser before sending.
5. Test with images blocked in Outlook to confirm text content remains readable.
