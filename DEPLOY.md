# Deploy Your Portfolio for Free

Your site is static (HTML, CSS, JS only), so you can host it on many free platforms. Here are simple options.

---

## Option 1: GitHub Pages (recommended)

**Best for:** Anyone with a GitHub account. You get a URL like `https://yourusername.github.io/portfolio`.

### Steps

1. **Create a GitHub account** at [github.com](https://github.com) if you don’t have one.

2. **Create a new repository**
   - Click **New repository**
   - Name it: `portfolio` (or `username.github.io` if you want the site at `https://username.github.io`)
   - Public, no need to add README
   - Create the repo

3. **Push your project**
   - In your project folder (`t:\Portfolio`), open a terminal and run:

   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   git push -u origin main
   ```

   Replace `YOUR_USERNAME` with your GitHub username.

4. **Turn on GitHub Pages**
   - In the repo: **Settings** → **Pages**
   - Under **Source** choose **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save

5. **Open your site**  
   After a minute or two, it will be at:
   - `https://YOUR_USERNAME.github.io/portfolio`  
   or, if you named the repo `username.github.io`:  
   - `https://YOUR_USERNAME.github.io`

---

## Option 2: Netlify (drag & drop)

**Best for:** No Git required; upload the folder once (or connect Git later).

### Steps

1. Go to [netlify.com](https://www.netlify.com) and sign up (free).

2. **Drag and drop**
   - In the Netlify dashboard, find **“Add new site”** → **“Deploy manually”**
   - Drag your **entire `Portfolio` folder** (the one that contains `index.html`, `styles.css`, `script.js`) into the drop zone.

3. Netlify will give you a URL like `https://random-name-123.netlify.app`. You can change it in **Site settings** → **Domain management** → **Edit site name**.

4. **(Optional)** Connect the same folder via Git later so every push auto-deploys.

---

## Option 3: Vercel

**Best for:** Fast deploys and a clean URL; works great with Git.

### Steps

1. Go to [vercel.com](https://vercel.com) and sign up (GitHub login is easiest).

2. **Import project**
   - Push your portfolio to GitHub (see Option 1, steps 2–3).
   - In Vercel: **Add New** → **Project** → **Import** your GitHub repo.
   - Leave build settings as default (no build command needed).
   - Deploy.

3. You’ll get a URL like `https://portfolio-xxx.vercel.app`. You can add a custom domain later in project settings.

---

## Option 4: Cloudflare Pages

**Best for:** Good performance and free bandwidth.

### Steps

1. Go to [pages.cloudflare.com](https://pages.cloudflare.com) and sign up.

2. **Create a project** → **Connect to Git** (push your portfolio to GitHub first) or **Direct Upload** (upload the folder).

3. If using Git: select the repo, branch **main**, build command blank, output directory **/** (or leave default). Deploy.

4. Your site will be at `https://your-project.pages.dev`.

---

## Before you deploy

- Replace placeholders in `index.html`:
  - **Your Name** (hero and footer)
  - **your@email.com**
  - **yourusername** (GitHub)
  - **yourprofile** (LinkedIn)
  - Project titles, descriptions, and links
  - About section: hobby and city
- Test locally: open `index.html` in your browser and click all links.

---

## Summary

| Service        | Ease of use     | URL example                          |
|----------------|-----------------|--------------------------------------|
| GitHub Pages   | Medium (Git)    | `username.github.io/portfolio`       |
| Netlify        | Easiest (drag)  | `yoursite.netlify.app`               |
| Vercel         | Easy (Git)      | `portfolio-xxx.vercel.app`           |
| Cloudflare     | Easy (Git/upload) | `yoursite.pages.dev`               |

For a first time, **Netlify drag-and-drop** is the quickest. If you’re comfortable with Git, **GitHub Pages** or **Vercel** are great and stay free for this kind of site.
