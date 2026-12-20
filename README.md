# contactFormBell

A simple, fully working contact-form website. A visitor fills in their name, email address, a subject and a message, and the message is emailed on through [Formspree](https://formspree.io). There is no server of our own, so nothing else needs to run for the form to work.

The site needs JavaScript turned on.

## How the form behaves

- All four fields are required, and the email field must hold an email address.
- While the message is sending, the button reads "Sending..." and can't be pressed again.
- When Formspree accepts the message, the form is replaced by a "Message Sent!" note with a button to send another.
- If sending fails, an error message appears above the button and what was typed stays in the form, so it can be sent again.

## Built with

React 18, TypeScript, Vite and Tailwind CSS, with icons from lucide-react.

## Running it yourself

You need Node.js 20 or newer.

```bash
npm ci            # install exactly what package-lock.json lists
npm run dev       # start a local server with live reload
npm run lint      # check the code with ESLint
npm run typecheck # check the TypeScript types
npm run build     # build the site into dist/
npm run preview   # serve the built site locally
```

Every pull request and every push to `main` runs the lint, the type check and the build on GitHub, so a change that breaks the site shows a red check before it is merged.

## Deploying

`npm run build` writes a static site to `dist/`, which is what gets published. The live site is hosted on Netlify.
