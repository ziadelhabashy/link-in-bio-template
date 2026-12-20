# 🔗 Link in bio page

> **Link in Bio Page – Free Linktree Alternative HTML Template**. Your own free link-in-bio page: photo, short bio, big link buttons and social icons. A simple Linktree alternative you host yourself.

One page for your Instagram or TikTok bio: your photo, a short bio, round social icons and big buttons to all your links. Make one button stand out, and change the three colours to match your style.

**Live demo:** https://ziadelhabashy.github.io/link-in-bio-template/

![Preview](preview.png)

## Use it in 3 steps

1. **Get your own copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. **Make it yours.** In your copy, open `index.html`, click the ✏️ pencil, change the text in the **EDIT THIS** block, and click **Commit changes**.
3. **Put it online.** Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. After a minute your page is at
   `https://YOUR-USERNAME.github.io/REPO-NAME/` and you can send that link.

## What to change

Open `index.html` and find the **EDIT THIS** block near the bottom:

```js
const CONFIG = {
  NAME: 'Your Name',
  HANDLE: '@yourname',
  BIO: '...',
  PHOTO: '',                       // e.g. 'me.jpg' next to index.html
  LINKS: [
    { icon: '✨', label: 'My latest project', note: 'Out now', url: '...', feature: true },
    ...
  ],
  SOCIAL: [ { type: 'instagram', url: '...' }, ... ],
  BACKGROUND: '#FFD9C7', TEXT: '#2A1611', ACCENT: '#FF4D2E',
  FOOTER: '...'
};
```

- **Adding your photo:** in your repo click **Add file → Upload files**, upload your picture (for example `me.jpg`), then write `PHOTO: 'me.jpg'`.
- Social icon types: instagram, tiktok, youtube, x, facebook, whatsapp, linkedin, github, email, website.
- No tracking and no account needed. Put your page link in your bio and you are done.

## Good to know

- It's one file (`index.html`). No install, no build step. Open it in any browser to try it.
- Works on phones and computers.
- Fonts load from Google Fonts, so it needs internet.
- You can also host it on Vercel or Netlify by dragging the folder in.

## License

MIT. Free to use, change and share, for anyone.

## More free templates

- [Restaurant Menu with QR Code](https://github.com/ziadelhabashy/restaurant-menu-template) · [live demo](https://ziadelhabashy.github.io/restaurant-menu-template/)
- [Coming Soon Page with Countdown](https://github.com/ziadelhabashy/coming-soon-template) · [live demo](https://ziadelhabashy.github.io/coming-soon-template/)
- [Printable Resume Page](https://github.com/ziadelhabashy/resume-template) · [live demo](https://ziadelhabashy.github.io/resume-template/)

## Keywords

link in bio, linktree alternative, free link in bio page, bio link website, instagram bio link, tiktok bio link, personal links page, html template
