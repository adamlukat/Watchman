Watchman by Megasis Network: website

index.html   The complete site, one file. Open it in a browser, or upload this folder to any static host (Vercel, Netlify, cPanel, S3).
favicon.svg  Browser tab icon (binocular mark).
source/      The editable design file from the Claude design canvas.

Page sections, top to bottom:
  Hero            What Watchman is, and who it serves (fleets, platforms, travellers)
  Who it's for    The four customer groups: who they are, their problem, what they get, the price
  The live picture  Animated demo map with simulated reports (clearly labelled as simulated)
  Watching        The problem and the evidence (ACLED, Eons Intelligence, CLEEN)
  How it works    Signal sources and confidence labels
  The app         Traveller app features
  Safety          Safety by design
  Join the pilot  Request-access form

Light and dark mode:
- The sun/moon button in the header switches themes. The site opens in dark mode
  (the brand default) and remembers each visitor's choice in their browser.

source/ also holds the designs for the command center, photo review and traffic
enforcement consoles, the fleet dashboard and driver conduct pages, and eight
traveller app screens (including the live photo camera). They open on the Claude design canvas.

Live photo reports:
- Photos can only be taken live in the Watchman camera. Gallery uploads are switched off.
- Each photo is sealed with its capture time and place, blurred (faces, plates) and
  stripped of hidden data, then checked by the team in the Photo review console.
- Photos that pass are published as "Suspected" incidents. The reporter is never named.

Traffic fines:
- Fines are calculated from FRSC, Lagos and FCT schedules and shown as what a ticket
  would cost. Only an authorised agency officer can issue a ticket.
- FCT amounts and the FRSC route-violation points still need confirming with the agencies.
- App users are only checked if they switch on Driver mode (consent, as the NDPA requires).

Before going live:
- The live map plays SIMULATED reports. Keep the "Simulated data" label until it is connected to the real Watchman feed.
- The "Request access" form does not send anywhere yet. Connect it to a form service or your backend.
- Prices are the indicative figures from the November 2026 business plan.
- Check the contact email in the footer (currently hello@megasisnetwork.co.uk).
- Have a lawyer review the disclaimer wording.
