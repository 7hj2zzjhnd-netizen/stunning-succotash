# Inner Flame Recording Co. — Website

This is the complete website for Inner Flame Recording Co.: five pages of
plain HTML and CSS, no subscriptions required. It's designed to be hosted **free
on GitHub Pages** — the only thing you ever pay for is your domain name
(usually $10–20/year).

**Pages:**

| File | Page |
|---|---|
| `index.html` | Homepage — the vibe, how you work, selected work |
| `about.html` | About Matthew — your story |
| `gear.html` | Gear list + gear philosophy |
| `contact.html` | Inquiry/demo form + 15-minute call booking |
| `gallery.html` | Photo gallery linking to Instagram |

---

## 1. Put the site live (free, ~5 minutes)

GitHub Pages hosts this site for free, with HTTPS included.

1. Merge this branch into `main` (or ask Claude to do it).
2. On GitHub, go to your repository → **Settings** → **Pages** (left sidebar).
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Pick branch **`main`** and folder **`/ (root)`**, then **Save**.
5. Wait a minute or two. Your site is now live at
   `https://<your-username>.github.io/<repository-name>/`.

Every time you edit a file and commit it to `main`, the live site updates
automatically within a minute or so. That's the whole workflow — no builds,
no deploys, no bills.

## 2. Connect your own domain

Buy your domain anywhere (Namecheap, Porkbun, Cloudflare, Google→Squarespace
Domains all work — Porkbun and Cloudflare tend to be cheapest). Then:

1. In the repo, create a file named `CNAME` (no extension) containing just
   your domain on one line, e.g. `innerflamerecords.com` — or set it in
   **Settings → Pages → Custom domain**, which creates that file for you.
2. At your domain registrar, add these DNS records:
   - **A records** for the bare domain (`innerflamerecords.com`) pointing to
     GitHub Pages' IPs: `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
   - **CNAME record** for `www` pointing to `<your-username>.github.io`
3. Back in **Settings → Pages**, once DNS verifies, check
   **Enforce HTTPS**.

Full official guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

Then cancel Squarespace. 🎉

## 3. Contact form (Formspree — free, ~5 minutes)

The inquiry form on `contact.html` sends submissions straight to your email
via [Formspree](https://formspree.io). The free plan (50 submissions/month)
is plenty to start.

1. Sign up free at https://formspree.io
2. Click **+ New form**, name it "Inner Flame Inquiries", and set the email
   where you want submissions delivered.
3. Copy the form's ID (it looks like `xzabcdef` in a URL like
   `https://formspree.io/f/xzabcdef`).
4. In `contact.html`, find `YOUR_FORM_ID` and replace it, so the form line
   reads: `action="https://formspree.io/f/xzabcdef"`.

That's it. Demo submissions come in as links (SoundCloud/Drive/Dropbox)
rather than file attachments — that keeps you on the free plan and is
standard practice for demo submission anyway.

**If you ever outgrow 50/month:** Web3Forms and Getform are similar
alternatives; or Formspree's paid tier adds file uploads.

## 4. Booking calls (Calendly — free, ~10 minutes)

The booking widget on `contact.html` uses [Calendly](https://calendly.com).
The free plan gives you one event type with unlimited bookings and built-in
Google Meet links — exactly what a 15-minute intro call needs.

1. Sign up free at https://calendly.com and connect your Google account
   (this auto-adds Google Meet links to every booking and syncs your
   calendar so people can't book over your sessions).
2. Create an event type: **"15 Minute Intro Call"**, 15 minutes, location =
   Google Meet. Set your available hours.
3. Copy your scheduling link (e.g. `https://calendly.com/innerflame/15min`).
4. In `contact.html`, replace `YOUR_CALENDLY_LINK` in **both** places
   (the embedded widget and the "open in new tab" button).

FaceTime: Calendly can't generate FaceTime links automatically, so the page
tells people to mention FaceTime in the booking notes and you send the link
yourself. (This is also how it works on paid platforms.)

**Alternative (no new account):** Google Calendar's built-in
[appointment schedules](https://support.google.com/calendar/answer/10729749)
are also free with a personal Google account and can be embedded the same
way — if you'd rather use that, grab its embed code and replace the
Calendly `<div>` + `<script>` block in `contact.html`.

## 5. Gallery / Instagram

All Instagram links across the site already point to
[@innerflamerecording.co](https://www.instagram.com/innerflamerecording.co).

To fill the photo grid, two options:

- **Option A — simple and free (recommended):** Save 6–12 favorite photos
  into an `images/` folder in this repo. Turn each placeholder tile into:
  ```html
  <a class="gallery-tile" href="https://www.instagram.com/p/POST_CODE/" target="_blank" rel="noopener">
    <img src="images/session1.jpg" alt="Tracking vocals for ...">
  </a>
  ```
  Each tile shows your photo and clicks through to the matching Instagram
  post. Refresh it whenever you post something you love.

- **Option B — auto-updating feed:** [Behold](https://behold.so) has a free
  tier that turns your Instagram feed into an embeddable widget. Create the
  widget there and paste its embed code in place of the
  `<div class="gallery-grid">…</div>` block.

## 6. Personalize the content

Every spot that needs your real content is marked two ways:

- **On the page:** an amber dashed "✏️ Placeholder" box you can see in the
  browser. **Delete these boxes** once you've replaced the content around
  them.
- **In the code:** comments starting with `EDIT ME:` explaining exactly
  what to do.

Checklist:

- [ ] `index.html` — replace the 3 "Selected Work" cards with real releases
      (each supports a Spotify/Bandcamp/SoundCloud embed: on the platform,
      choose Share → Embed, copy the `<iframe>` code, paste it over the
      dashed "embed slot" box)
- [ ] `about.html` — the story is drafted from your existing site and
      public listings; check every fact, fill in the [bracketed] details,
      and add a photo of yourself
- [ ] `gear.html` — copy your real gear list over from
      innerflamerecording.co/gear (the lists there now are a formatting
      template; the old site blocks robots so it couldn't be copied
      automatically)
- [ ] `contact.html` — Formspree ID + Calendly link (steps above)
- [ ] `gallery.html` — add real photos
- [ ] Add your logo (see "Adding your logo" below)
- [ ] Delete every `placeholder-note` box as you finish each page
- [ ] All copy — tweak anything that doesn't sound like you. The words
      there now are a starting voice, not gospel.

## Adding your logo

The flame mark in the header is a stand-in SVG. To use your real logo:

1. Put the file in an `images/` folder (PNG with transparent background,
   or SVG, works best on the dark background).
2. In each HTML page, find the `<a class="brand" ...>` block in the header
   and replace the inline `<svg>...</svg>` with:
   ```html
   <img src="images/logo.png" alt="Inner Flame Recording Co." style="height: 26px;">
   ```
   If your logo already includes the words "Inner Flame Recording Co.",
   also delete the text after the image so it isn't doubled.

**Adding images:** create an `images/` folder in the repo, drop files in,
and reference them like `<img src="images/matthew.jpg" alt="...">`. Keep
photos under ~500KB each so pages load fast (export at ~1600px wide).

## Changing the look

All colors live at the top of `css/style.css` in the `:root` block —
change `--flame`, `--bg`, etc. and the whole site follows. The accent is
currently the brand yellow (`--flame: #f0b428`); if your logo uses a
slightly different yellow, update that one variable to match it exactly. Fonts are
[Fraunces](https://fonts.google.com/specimen/Fraunces) (headlines) and
[Inter](https://fonts.google.com/specimen/Inter) (body), loaded from Google
Fonts in each page's `<head>`.

## Editing without touching a code editor

You can edit any file directly on GitHub.com: open the file, click the
pencil icon, make your change, and commit. The live site updates
automatically. Or just ask Claude to make the changes for you.
