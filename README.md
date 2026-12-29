# Archive store

Next.js + Supabase product archive. Shop at `/`, admin at `/admin`.
You need Node.js 20.9 or newer.

## 1. Create the database (about 10 minutes)
1. Create a project at https://supabase.com.
2. **SQL Editor > New query**: paste all of `supabase/schema.sql` and press Run.
3. **Authentication > Users > Add user**: your email and a strong password, with "Auto Confirm" ticked.
4. Open `supabase/make-admin.sql`, change the email, run it in the SQL Editor. It should report 1 row.
5. **Authentication > Sign In / Providers**: turn off "Allow new users to sign up".

## 2. Run it on your computer
1. Copy `.env.example` to `.env.local`.
2. Fill in the Project URL and the anon (publishable) key from your Supabase project's API settings.
   Never use the `service_role` / secret key here.
3. In this folder: `npm install`, then `npm run dev`.
4. Open http://localhost:3000 and http://localhost:3000/admin.

## 3. Put it online (Netlify)
1. Push this folder to a GitHub repository (`.env.local` is ignored automatically).
2. On https://netlify.com choose "Add new project > Import from Git".
3. Add the two variables from `.env.local` under Environment variables, then deploy.

Vercel also works, but its free Hobby plan is for non-commercial sites only.

## Auto-fill
In the product form, paste a link and press "Auto-fill from link". It works on pages that publish
standard product data (many shops do). Some marketplaces block it; fill those in by hand.

## Check live updates once
Open the shop in one window and `/admin` in another. Change a price. The shop should update
within a few seconds without a refresh. If it does not, check that `products`, `categories` and
`site_settings` are listed in the `supabase_realtime` publication (Database > Publications).

## Good to know
- Free Supabase projects pause after about a week without activity. Resume from the Supabase dashboard.
- Images are resized to 1600px at most and converted to WEBP (JPEG/PNG where the browser cannot).
  The grid crops them to 3:4, so keep the item centred.
- Descriptions show as a hover tooltip. Cards show only image, name and price, like the reference.
- Featured products sort first. Untick "Show featured products first" for pure newest-first.
