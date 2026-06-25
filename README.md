# Vexora Digital Studio - website (updated build)

This is the updated version of the Vexora agency site (3D hero, before/after redesign demo, upgraded contact form, live AI voice assistant). The previous version lives in the sibling `Digital agency vexora` folder, untouched.

## Running it

Two processes need to run side by side: the Vite frontend and the small Retell AI backend that powers the "Ask Ava" voice widget.

```bash
# Terminal 1 - frontend
npm install
npm run dev

# Terminal 2 - voice agent backend (only needed for the chat widget to work)
npm run dev:agent-backend
```

The backend listens on port 5182 by default (see `server/.env`). If you ever need to recreate or update the voice agent's persona/voice, edit `server/setup-web-agent.js` and re-run `npm run setup:agent`.

## Things to do before launching for real

- **reCAPTCHA**: the contact form currently uses Google's public *test* site key, which always passes. Get a real key at [google.com/recaptcha](https://www.google.com/recaptcha/about/) and swap it into `src/pages/Contact.tsx` (`RECAPTCHA_TEST_SITE_KEY`).
- **Contact form submission**: the form doesn't send anywhere yet. Wire it to Web3Forms, Formspree, or a real backend, and make sure uploaded files are actually forwarded somewhere.
- **Voice agent backend hosting**: `server/server.js` is built for local dev. To use the chat widget in production, deploy it (e.g. as a small Node service or serverless function) and update `WEB_CALL_ENDPOINT` in `src/components/ChatWidget.tsx` to point at it. Never expose `RETELL_API_KEY` to the browser - it must stay server-side.
- **Images**: AI-generated photos in `public/images/` are concept work, not real client photos - keep them labeled as such until there are real client projects to show.
