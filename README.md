# Esquadrillo Robotics website

A single-page website for Esquadrillo Robotics, S.L.U. (Barcelona). Visitors can reserve a free assessment, a demo visit or a business consultation with their name, contact details and preferred date.

It is plain HTML, CSS and JavaScript with no build step, so it runs on GitHub Pages as it is.

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `esquadrillo-web`.
2. Upload `index.html`, `README.md` and `.nojekyll` to the root of the repository.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After a minute or two the site is live at `https://<your-user>.github.io/esquadrillo-web/`.

To use your own domain (for example `www.esquadrillo.com`), add it under **Settings → Pages → Custom domain** and point your DNS to GitHub as GitHub explains on that screen.

## Turn on the booking form

GitHub Pages only serves static files, so reservations need a form service to send them to your inbox. Formspree's free plan is enough to start.

1. Create a free account at formspree.io and create a new form. It gives you a URL like `https://formspree.io/f/abcdwxyz`.
2. Open `index.html`, find these two lines near the bottom and fill them in:

   ```js
   const FORM_ENDPOINT = "https://formspree.io/f/abcdwxyz";
   const CONTACT_EMAIL = "hola@yourdomain.com";
   ```

3. Commit the change. Every reservation now arrives by email with the name, contact, service, date, time of day, meeting place and address.

Until `FORM_ENDPOINT` is filled in, the form tells visitors that online booking isn't active yet and shows `CONTACT_EMAIL` if you set it.

## Check before going live

These sentences are promises to customers. Make sure each one is true, or edit it in `index.html`:

- "We confirm within one working day"
- "Support in Spanish, Catalan and English"
- "Rent first, decide later" and "you can return the robot if it isn't right"
- "Full data deletion on request"
- "Maintenance, repairs and software updates are part of the service"

If you have an office address, you can rename the option "At Esquadrillo, Barcelona" to show it.

Also add the legal pages required in Spain (Aviso legal, Política de privacidad, cookies) and link them in the footer before collecting personal data.
