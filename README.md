# YouTube Comment Picker Landing Page

A standalone, responsive HTML landing page for a YouTube Comment Picker.

## Files

- `index.html` — complete landing page with HTML, CSS, structured data, responsive layout, SEO metadata, 2,000+ words of original copy, and links to the live picker.
- `README.md` — publishing instructions.

## Before publishing

1. Open `index.html`.
2. Change the Open Graph URL:
   `https://theytcommentfinder.github.io/`
   to your actual GitHub Pages URL.
3. If you use a custom domain for the GitHub Pages site, change it to that URL.
4. Review the author/publisher information and add a real About/Contact link if you have one.
5. Keep the tool URL unchanged unless the tool URL changes:
   `https://theytcommentfinder.com/youtube-comment-picker`

## Publish on GitHub Pages

### Option A — GitHub website

1. Sign in to GitHub.
2. Click **New repository**.
3. Give the repository a name such as `youtube-comment-picker`.
4. Set it to **Public**.
5. Create the repository.
6. Upload `index.html` and `README.md`.
7. Open the repository's **Settings**.
8. Select **Pages** under **Code and automation**.
9. Under **Build and deployment**, choose **Deploy from a branch**.
10. Select the `main` branch and `/ (root)`.
11. Click **Save**.
12. Wait for GitHub to build the site. GitHub will show the published Pages URL in the Pages settings.

### Option B — Git command line

After creating the GitHub repository:

```bash
git clone https://github.com/YOUR-USERNAME/youtube-comment-picker.git
cd youtube-comment-picker
# copy index.html and README.md into this folder
git add .
git commit -m "Add YouTube Comment Picker landing page"
git push origin main
```

Then enable GitHub Pages from **Settings → Pages → Deploy from a branch → main → / (root)**.

## Custom domain

If you want the landing page on your own domain:

1. Open **Settings → Pages** in the repository.
2. Enter the custom domain.
3. Configure the DNS records required by GitHub Pages at your domain provider.
4. Enable HTTPS after GitHub verifies the domain.

## SEO after publishing

- Add the final published URL to Google Search Console.
- Submit the page URL for indexing.
- Add the final URL to your XML sitemap if the site has one.
- Link to the page from relevant pages on your main site.
- Do not create multiple near-identical landing pages just to target the same keyword.
- Add genuine author/about information rather than fabricated credentials.
- Keep giveaway claims accurate and update policy-related information when needed.
