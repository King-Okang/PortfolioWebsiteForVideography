# Portfolio

A portfolio site for images, design, video and code projects. Visitors see a filterable gallery with a lightbox. You upload and delete work from a password-protected **/admin** page.

- **Next.js** (App Router) and plain CSS. Light and dark themes follow the visitor's system setting.
- **Vercel Blob** stores uploaded files. Browsers upload straight to Blob, so large videos (up to 500 MB) work.
- With no Blob token set, uploads are saved in `./.data` on your computer, which is handy for trying it out.

## Personalise

Edit `site.config.ts` with your details:

- Your name, role, headline and intro. Wrap words in `*asterisks*` to highlight them in the headline.
- The "Available for work" badge, email, location and stats.
- Your About text and services. The services also run in the scrolling band across the page.
- Social links.
- `photo`: put a picture in the `public/` folder (for example `public/me.jpg`) and set `photo: '/me.jpg'`.

## Run locally

1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env.local` and set `ADMIN_PASSWORD`.
3. Run:
   ```npm
   npm install
   npm run dev
   ```
4. Open http://localhost:3000. Go to http://localhost:3000/admin to log in and upload work.

## Deploy to Vercel

1. Push this folder to a GitHub repo and import it at vercel.com/new. You can also run `npx vercel` from this folder.
2. In the Vercel project, go to **Settings → Environment Variables** and add `ADMIN_PASSWORD` with a strong password.
3. Go to **Storage → Create → Blob**, create a store, and connect it to the project. This adds `BLOB_READ_WRITE_TOKEN` for you.
4. Redeploy, then visit `https://your-site.vercel.app/admin`.

Note: anything uploaded in local mode stays in `.data` on your computer and is not copied to Vercel. Upload your work again through the live `/admin` page.

## How it works

| Path | What it does |
| --- | --- |
| `app/page.tsx` | Public home page. Cached, and refreshed as soon as you add or delete work |
| `components/Gallery.tsx` | Filter chips, masonry grid, lightbox (←/→/Esc) |
| `app/admin/page.tsx` | Login, or the upload dashboard once logged in |
| `lib/storage.ts` | Saves each work as `works/<id>.json`, in Blob or in `.data` |
| `lib/auth.ts` | Password check and signed 7-day session cookie |
| `app/api/upload` | Issues Blob client-upload tokens (admin only) |
