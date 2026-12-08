# Story Snith AI

Live site: https://storysnith-ai.netlify.app/

Animated teaching stories for children, told with music and narration in English, Telugu and Hindi. Static site: no build step.

## Files
- `index.html` the whole site
- `support.js` the runtime the page needs (keep it next to index.html)
- `netlify.toml` Netlify settings

## Deploy on Netlify
- Drag and drop: open app.netlify.com/drop and drop this folder.
- Or from GitHub: New site > Import from Git > pick this repo. Leave the build command empty. Publish directory: `.`

## Push to GitHub
```
git init
git add .
git commit -m "Story Snith AI"
git branch -M main
git remote add origin https://github.com/<your-username>/story-snith-ai.git
git push -u origin main
```

## Notes
- Narration uses the browser's built-in voices. Telugu and Hindi need a voice installed on the device (Edge and Android usually have one).
- Hindi and Telugu story text should be reviewed by a native speaker before real use.
- Fonts load from Google Fonts, so the page needs internet for the intended look.
