# StudyMate free website / PWA

A static, responsive learning website starter. It can be hosted on free static hosting and installed on compatible phones as a PWA.

## Included
- Responsive home dashboard
- Classes 6–12 selector
- Eight subject sections and starter topic outlines
- Topic completion saved in the current browser using localStorage
- Sample Java encapsulation quiz
- Progress dashboard
- PWA manifest, SVG icon and basic service worker

## Publish free with GitHub Pages
1. Create a free GitHub account and a new public repository named `studymate`.
2. Upload all four website files (`index.html`, `manifest.webmanifest`, `icon.svg`, `sw.js`) to the repository root.
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your URL will look like `https://YOUR-USERNAME.github.io/studymate/`.

Alternative: deploy the folder using Netlify Drop (https://app.netlify.com/drop) for a free hosted preview. Check current free-plan limits.

## Important before public launch
This is a functional starter website, not a complete curriculum platform. The listed topics are placeholders/outlines, not full notes or verified board-specific content. Add and review actual lessons, solved questions, exam papers and videos. Add a privacy notice and support contact. If adding accounts, analytics, ads, payments or collecting children's personal data, implement appropriate security, consent, privacy and legal requirements. Test on phones and browsers.

## PWA note
The site should be served over HTTPS for service workers and installability. GitHub Pages and Netlify provide HTTPS. Browser install prompts vary by platform; iOS users can use Safari's Share → Add to Home Screen.
