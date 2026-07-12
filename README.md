# Beleza Natural - Clinic Website

Single-file bilingual (PT/EN) website for your aesthetic clinic. No server, no database, no monthly costs.

## How To Set Up

### 1. Edit Your Info

Open `index.html` in any text editor. Scroll to the top where you see:

```js
const CONFIG = {
  whatsapp: '5511999999999',
  phone: '(11) 99999-9999',
  email: 'contato@beleza-natural.com.br',
  ...
};
```

Change the values in quotes to your real information. The site updates automatically.

### 2. Add Your Photos

Replace the SVG files in the `images/` folder with your own clinic photos. Keep the same filenames or update the `<img src>` paths in `index.html`.

### 3. Add Your Videos

Replace the YouTube video IDs in CONFIG.youtubeVideos with links to your own clinic videos.

### 4. Get Form Emails

Sign up free at formspree.io, create a form, and paste your form ID into CONFIG.formAction.

### 5. Put It Online

Drag the entire `botox-clinic/` folder to any of these (all free):
- **Netlify** - netlify.com
- **Vercel** - vercel.com
- **GitHub Pages** - push to a repo

That is it. Open the site, test the language toggle, check the WhatsApp link, submit a test form.
