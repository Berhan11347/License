# Consultancy Launch Tracker

A mobile-friendly checklist web app for tracking the launch of an architectural and multidisciplinary consultancy.

## Included
- 12 phases and task-level checkboxes
- Critical milestone gates
- Progress percentage and task counts
- Search, expand and collapse
- Automatic saving in the current browser/device
- Export/import JSON backup
- PWA manifest and service worker for install/offline use after first load

## Free hosting (recommended)
1. Extract this ZIP.
2. Create a free GitHub repository (for example `consultancy-launch-tracker`).
3. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the repository root.
4. In GitHub: Settings -> Pages -> Deploy from a branch -> select `main` and `/ (root)` -> Save.
5. Wait for GitHub Pages to publish the site. Open the URL shown in Settings -> Pages.
6. On Android Chrome, open the URL -> browser menu (three dots) -> Add to Home screen / Install app.

Alternative: drag the extracted folder into a new Netlify site for free static hosting.

## Important
Progress is stored locally in the browser on each device. It does not automatically sync between phones or computers. Use Export backup and Import backup to move progress between devices. For multi-device cloud sync, a backend/database and authentication would be needed.
