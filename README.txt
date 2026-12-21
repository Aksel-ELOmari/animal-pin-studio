ANIMAL PIN STUDIO — GITHUB PAGES SETUP

1. Before publishing:
   - Open privacy.html and terms.html.
   - Replace [ADD YOUR CONTACT EMAIL BEFORE PUBLISHING] with an email address you control.
   - Review the privacy policy carefully and make sure it accurately describes your real Make scenario, Google Sheet, image provider, AI provider, and data retention.
   - Do not claim the app does something it does not do.

2. Create a new PUBLIC GitHub repository, for example:
   animal-pin-studio

3. Upload these four files to the repository root:
   index.html
   privacy.html
   terms.html
   style.css

4. In the repository, open Settings > Pages.
   - Under Build and deployment, choose Deploy from a branch.
   - Select branch: main
   - Select folder: / (root)
   - Save.

5. Wait for GitHub Pages to publish. Your website URL will look like:
   https://YOUR-GITHUB-USERNAME.github.io/animal-pin-studio/

6. Test these URLs in a private/incognito browser window:
   https://YOUR-GITHUB-USERNAME.github.io/animal-pin-studio/
   https://YOUR-GITHUB-USERNAME.github.io/animal-pin-studio/privacy.html
   https://YOUR-GITHUB-USERNAME.github.io/animal-pin-studio/terms.html

7. Only submit the public website and privacy-policy URLs to Pinterest after checking their developer requirements and confirming the content is accurate.

IMPORTANT:
- This is a starter website, not a guarantee of Pinterest API approval.
- A public URL does not guarantee approval for Pinterest API access.
- Do not put API keys, OAuth client secrets, access tokens, or private credentials in these files or in a public GitHub repository.
- Pinterest may require a redirect/callback URL and additional app details in its developer portal. Configure those separately according to the current Pinterest documentation.
