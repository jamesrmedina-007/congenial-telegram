# Pan De Vida Multi-Page Website

## Pages
- Home
- About
- Services and location
- Events
- Prayer request
- Giving
- Livestream and media
- Contact
- Thank-you confirmation

## Publishing
This is a static HTML/CSS/JavaScript website. Upload the complete folder to Netlify, Cloudflare Pages, GitHub Pages, or your current host.

### Prayer form
The prayer form is configured for Netlify Forms:
1. Deploy the full folder to Netlify.
2. Submit one test request.
3. In Netlify, open Forms and configure email notifications for church leadership.
4. Limit access to prayer submissions to authorized leaders.

If publishing on another host, connect the form to that host's form service or a secure backend. Do not collect prayer requests without configuring a recipient and privacy controls.

### Giving
The verified public giving instruction currently used is:
Text the word "give" to (720) 704-1112.

Confirm the number with church leadership before public launch.

### Updating events
Edit the `events` array in `assets/app.js`. Special events were not assigned fixed dates because no reliable complete public calendar was found. Facebook and Instagram buttons direct visitors to current announcements.

### Livestream
The website uses:
- Channel: https://www.youtube.com/@pdvradioint
- Live page: https://www.youtube.com/@pdvradioint/live

The live page opens the active broadcast when one exists.

### Confirm before launch
- Confirm all service times.
- Confirm church phone/email if you want them displayed.
- Add an official logo and approved church photos.
- Confirm who receives prayer requests.
- Confirm donation receipt/contact process.
