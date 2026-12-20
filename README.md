# Daywise website

A static site: a homepage, four guide pages, and a privacy page. No server or database needed.

## Publish on GitHub Pages (free)

1. On github.com, create a **new public repository** named `daywise`.
   (GitHub Pages is free only for public repositories. Your app's code stays in the private DailyLog repo.)
2. On the new repository's page, choose **uploading an existing file**. Drag in everything in this folder **except** the `_build` folder:
   `index.html`, the other `.html` files, `style.css`, `sitemap.xml`, `robots.txt` and the `img` folder. Then click **Commit changes**.
3. In the repository, go to **Settings → Pages**. Under Source, choose **Deploy from a branch**, then **main** and **/ (root)**, and click **Save**.
4. After 1–2 minutes the site is live at
   https://shubhangitpatil9-hue.github.io/daywise/

## After it's live

- **Google Search Console** (search.google.com/search-console): add the site as a **URL prefix** property using the address above, verify it with the HTML-tag method, then under Sitemaps submit `sitemap.xml`.
- **App Store Connect**: you can set the **Marketing URL** to the site and point the **Privacy Policy URL** to `.../daywise/privacy.html`. This only takes effect with the next app version.
- Put the link in your Instagram, YouTube, Reddit and Quora profiles.

## Changing the site

Edit the page sources in `_build/pages/`, then run:

    python3 _build/build.py

and upload the changed files again.

If you buy your own domain, change `BASE_URL` at the top of `_build/build.py`, run the build again, and set the domain in Settings → Pages → Custom domain.
