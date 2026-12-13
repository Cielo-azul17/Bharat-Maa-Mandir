# Bharat Maa Mandir — Netlify deployment

This folder is the complete, ready-to-publish website. It is a static site:
there is **no build step, no npm install, no server, no database and no login**.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole website (all images, styles and scripts are inside it) |
| `netlify.toml` | Netlify settings: no build, publish this folder, security headers |
| `favicon.ico`, `favicon.png`, `apple-touch-icon.png` | Browser tab / home-screen icons |
| `robots.txt` | Lets search engines index the site |

## Netlify settings

- **Build command:** leave empty
- **Publish directory:** `.` (this folder)
- **Environment variables:** none needed

## Deploy — easiest way (drag and drop)

1. Unzip `bharat-maa-mandir-netlify.zip`. You get a folder called `bharat-maa-mandir`.
2. Go to <https://app.netlify.com> and log in.
3. Open **Sites** and choose **Add new site → Deploy manually**.
4. Drag the **`bharat-maa-mandir` folder** (the folder itself, not the zip) onto the upload box.
5. Wait for "Published", then open the link Netlify gives you.
6. Optional: **Site configuration → Domain management** to add your own domain
   (for example bharatmamandir.com).

## Deploy — from GitHub (if you prefer)

1. Put the contents of this folder in a GitHub repository (index.html at the top level).
2. In Netlify: **Add new site → Import an existing project → GitHub**, pick the repository.
3. Leave the build command empty and the publish directory as `.` — Netlify reads `netlify.toml`.
4. Click **Deploy**.

## External services the site uses (already configured — nothing to set up)

| Service | Used for | Notes |
|---|---|---|
| **Web3Forms** (api.web3forms.com) | Contact form "Send Request" emails | The access key is inside `index.html`. Web3Forms keys are designed to be public; they can only send form emails to the address registered with that key. Submissions go to the email that owns the key. To change the receiving email, create a new key at <https://web3forms.com> and replace `86b7f14f-a96f-4f83-ae8d-a6dcd05e6dd6` in `index.html`. |
| **Google Fonts** | Cormorant Garamond, Yatra One, Mukta and other fonts | Loaded automatically. |
| **Pexels** | Photo on the "Houses for the Underprivileged" Seva card | If it can't load, a built-in copy is shown instead. |
| **YouTube** | The two video cards link to youtu.be | Opens YouTube in a new tab. |

## After deploying — quick check

1. Open the site on a phone and a computer.
2. Tap each top-menu item; each should scroll to its section.
3. Switch हिं / EN.
4. Tap a phone number on mobile — your phone's dialler should open.
5. Send one test message through the Contact form and confirm it arrives in the
   Web3Forms inbox email.
