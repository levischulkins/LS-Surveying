# Levi Schulkins | Surveying & Consulting

A static website. Open `public/index.html` for a local preview. No build dependencies are required.

Import this GitHub repository into Netlify and select `main` as the production branch. Leave the build command blank. The publish directory is `public`, already set in `netlify.toml`. Pushes to the production branch trigger redeployment.

Enable form detection in the Netlify project before deploying the enquiry form. Verified submissions appear under Forms → project-enquiry. The form uses a honeypot field for spam filtering and redirects to `/enquiry-received/` on submission. Update public contact information in `public/index.html`.
