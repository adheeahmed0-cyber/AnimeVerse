# AnimeVerse

An anime discovery guide and character encyclopedia built with HTML, CSS and vanilla JavaScript. No backend, database or build step.

## Put it on GitHub Pages
1. Create a repository on GitHub.
2. Upload everything **inside** the `AnimeVerse` folder, keeping the `css`, `js` and `data` folders. `index.html` must be at the top level.
3. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. Wait a minute and open the address GitHub shows.

To try it on your computer, double-click `index.html`.

## Admin panel
Open `admin.html`. Username `admin`, password `animeverse123`.

**This login is not secure.** It runs in the browser, so anyone who reads the code can get past it. Real admin security needs a backend with proper authentication.

## Who sees admin changes
Changes are saved with LocalStorage, so they appear only in the browser where you made them. To publish them to visitors:
1. Admin > Data backup > **Download default-data.json**.
2. Replace `data/default-data.json` in your repository with the downloaded file.

A browser that has its own saved admin changes keeps showing those. Use **Restore defaults** there to see the published data.

`js/default-data.js` is a copy of the original data used only when the site is opened from disk. You do not need to change it for GitHub Pages.

## Content and images
- Covers and avatars are generated abstract art. Add your own images in the admin panel by URL or upload. Use images you have permission to use.
- Ratings and popularity are made-up sample values.
- Episode counts and statuses are a snapshot and may be out of date, especially for ongoing series.
- Uploaded images are resized, but browser storage is limited (usually about 5 MB). Image URLs take far less space.
