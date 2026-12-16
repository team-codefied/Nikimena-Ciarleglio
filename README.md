# Nikimena Ciarleglio author website

Static site: one `index.html` with Home, Author Bio, Books, Contact and Privacy policy views, plus images in `assets/images` trailers in `assets/video` and songs in `assets/audio`. No build step and no dependencies.

## Deploy on Vercel

**Option 1: drag and drop**
1. Sign in at vercel.com and choose Add New, then Project.
2. Upload this folder (or push it to a GitHub repository and import the repository).
3. Framework preset: Other. Leave the build command and output directory empty.
4. Click Deploy.

**Option 2: command line**
```
npm i -g vercel
cd nikimena-site
vercel        # first deploy, answer the prompts
vercel --prod # publish to production
```

Then add her domain under Project, Settings, Domains.

## Before going live

Open `index.html`, find this line near the bottom, and fill in the 3 values:

```
const SITE = { email: "", facebook: "", instagram: "" };
```

- `email`: her contact address. It appears on the Contact page and in the footer, and the contact form uses it.
- `facebook` and `instagram`: full profile links, starting with https://

Until they are filled, the social icons show but do not link anywhere.

## Contact form

The form has no server. When a visitor fills it in, it prepares the message, opens their email app addressed to her, and offers a Copy button. To receive submissions directly instead, connect a form service (for example Formspree) or a Vercel function with an email provider.

## Images

Replace any file in `assets/images` with a new one of the same name. The covers are about 385 px tall; full-size covers (at least 1600 px tall) will look sharper.

## Videos

The 2 Three Kings trailers are in `assets/video` (MP4 with poster images) and play on the home page. Replace a file with one of the same name to update it.

## Songs

The 3 Anemikin songs are in `assets/audio` (MP3 with square cover art) and play on the home page under the trailers.

## Pages

Pages are views of one file, opened by link: `/#home`, `/#author`, `/#books`, `/#contact`, `/#privacy`.
