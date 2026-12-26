# #freyajoshireels — free-first website starter

## Included
- Responsive futuristic creator homepage
- Reel archive grid with category filtering and search
- Reel cards open the original Instagram/Facebook post
- Editable `reels.json` data file
- No paid libraries or build tools required

## Preview locally
Open `index.html` in a modern browser. For best results, serve this folder with a local static server.

## Add historical and new Reels
Edit `reels.json`. Add one object per public Reel:
```json
{
  "title": "Switzerland memories",
  "caption": "A short description of the Reel",
  "category": "Travel",
  "date": "2026-11-28",
  "url": "https://www.instagram.com/reel/EXAMPLE/",
  "thumbnail": ""
}
```
Allowed categories: Motivation, Travel, Facts, Lifestyle, Family, Other.
Use publicly accessible image URLs for optional thumbnails. Keep `reels.json` valid JSON.

## Free deployment on Cloudflare Pages
1. Create/sign in to a Cloudflare account.
2. Open Workers & Pages → Create application → Pages → Upload assets (direct upload).
3. Upload the contents of this folder (not the ZIP itself) or connect a Git repository.
4. Choose project name `freyajoshireels` if available. Cloudflare assigns a `*.pages.dev` address.
5. Visit the generated URL and test it on mobile.

Cloudflare Pages project-name availability is not guaranteed. A Pages site is not live until you complete deployment in your own account.

## Important: social automation is not connected yet
This is the front-end starter, not an authenticated Meta integration.
- Instagram Creator/Professional accounts can use Meta's Instagram Platform APIs, but access requires a Meta developer app, permissions, account linkage and access tokens.
- A personal Facebook profile has limited API access; it is not equivalent to a Facebook Page feed. Do not assume all personal-profile Reels can be automatically fetched.
- For secure automation, use a backend/serverless function to call Meta APIs. Never put app secrets or access tokens in `index.html`, `reels.json`, or public JavaScript.
- The website currently displays links to original Reels rather than copying/rehosting video files. This keeps hosting/storage needs low and preserves the original platform as the video source.

## Suggested next step for automation
Create or use a Facebook Page and connect the Instagram professional account to it if Meta's current account requirements call for it. Then create a Meta developer app and configure authorised read access. The exact permissions and review requirements must be checked against Meta's current documentation before enabling sync.
