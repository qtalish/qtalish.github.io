# Talish Qazi — Personal Website

A minimal, responsive starter portfolio for GitHub Pages.

## Files
- `index.html` — page content, metadata, and Person structured data
- `style.css` — responsive visual design

## Before publishing
1. Create a public GitHub repository named exactly `YOUR-GITHUB-USERNAME.github.io`.
2. Replace `YOUR-GITHUB-USERNAME` in the JSON-LD `url` in `index.html` with your actual GitHub username.
3. Personalize the About section and replace the sample project descriptions.
4. Add your LinkedIn profile URL to the JSON-LD `sameAs` array if you want Google to associate it with this site.
5. Review the Instagram and Facebook URLs in `sameAs`.

Privacy note: The social URLs in `sameAs` do not appear as visible links on the page. However, they are present in the public page source and can be found by someone who inspects it. They are not secret. Your Instagram can remain private; this does not expose private posts.

## Publish with GitHub Pages
1. Push `index.html` and `style.css` to the `main` branch at the repository root.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`, then save.
5. Wait for deployment, then visit `https://YOUR-GITHUB-USERNAME.github.io/`.

## After publishing
- Open the website on desktop and mobile.
- Check that the page title and description look right.
- Set up Google Search Console and verify ownership of the GitHub Pages URL.
- Request indexing of the homepage. Indexing and ranking are controlled by Google and are not guaranteed.
