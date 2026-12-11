# Hoffy Motorsports

Sample website for Hoffy Motorsports, Nick Hoffman's ceramic coating and detailing business in North Canton, Ohio (Northeast Ohio). Mobile detailing, with pick-up service available, and a Brixton Forged wheel dealer.

- **Phone (call or text):** 330-904-1019
- **Email:** hoffymotorsports@yahoo.com
- **Instagram:** https://www.instagram.com/hoffy_motorsports/
- **Facebook:** https://www.facebook.com/hoffymotorsports
- **Live URL:** https://hoffy-motorsports.apps.airoxlab.com/

## Sources

All content comes from the business's own public profiles, read Dec 11, 2026:

- **Instagram:** bio, post captions and photos.
- **Facebook:** intro, contact details, logo, and reviews quoted word for word.
- **Google Maps:** two unclaimed listings with the same details.

No prices, hours or services were invented. Every photo is their own work. The street address is intentionally left off because it is a home.

## Files

- `index.html`: the whole site (inline CSS and JS, Google Fonts).
- `img/`: WebP photos and logo, plus `og-hoffy-motorsports.jpg` for link previews.
- `FACTS.md`: research notes with a source for every fact. Private, git-ignored and never deployed.

## Deploy notes

- Static site. Serve the folder as-is.
- Canonical and og:url point to `https://hoffy-motorsports.apps.airoxlab.com/`.
- The Sendra tracker is loaded right before `</body>`.
- After editing, re-run `python -I sendra-track.py hoffy-motorsports` from the parent folder to tag new sections and links (it's idempotent).
- The booking form opens the visitor's texting app (`sms:+13309041019`) with their details filled in, and reports `Booking form sent · <service>` to Sendra.
