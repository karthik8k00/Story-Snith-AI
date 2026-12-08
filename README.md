# Story Snith AI

**Live site: https://storysnith-ai.netlify.app/**

Children rarely remember a lecture, but they remember a story. Story Snith AI turns a lesson a parent wants to teach, like brushing teeth before bed or telling the truth, into a short animated story starring the people the child loves. It comes with narration and background music, in English, Telugu and Hindi.

I built this as a design prototype to explore how a family-first storytelling tool could look, sound and feel.

## What it does

- **Start from an idea.** Type what you want your child to learn, or pick one of five ready lessons: brushing teeth, fear of the dark, sharing, road safety and telling the truth.
- **Make it personal.** Add the child's name and choose who appears in the story, such as Nani, Dadu, Mama or the family dog. Family members appear only with their permission.
- **Three languages.** Read and hear each story in English, Telugu or Hindi. The story text, quiz and ending change together.
- **Animated scenes.** Each story has four scenes with moving characters, matching backgrounds and a camera that follows the action.
- **Sound.** Narration with word-by-word highlighting, a music score that fits each lesson, soft sound effects, and a Bedtime mode that slows and quiets everything.
- **Small interactions.** Tap any character and they say hello. A short quiz after the story checks what the child took away.

## Run it locally

There is no build step. You only need a static file server, because the page loads `support.js` next to it.

```bash
git clone https://github.com/<your-username>/story-snith-ai.git
cd story-snith-ai
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: layout, styles, story content and logic |
| `support.js` | The runtime the page depends on. Keep it beside `index.html` |
| `netlify.toml` | Hosting settings for Netlify |

## Deploy

**Netlify.** Drag the project folder onto https://app.netlify.com/drop, or import the GitHub repository. Leave the build command empty and set the publish directory to `.`.

**GitHub.** Push the folder to a new repository and connect it to Netlify so every push updates the live site.

## Good to know

- Narration uses the voices already on the visitor's device. Telugu and Hindi need an installed voice for that language; Edge and Android phones usually have one. Without it, the story still plays with highlighted text and music.
- The Hindi and Telugu stories were machine-translated and have not been reviewed by a native speaker. Please have them checked before using them with children.
- Only the story, quiz and ending change language. The rest of the page stays in English.
- Fonts come from Google Fonts, so an internet connection is needed for the intended look.

## Roadmap

- Native-speaker review of the Hindi and Telugu stories
- Page interface in Telugu and Hindi
- More lessons and more languages
- Real story generation from a parent's own idea

## Author

Built by Karthik Ganipineni, B.Tech Computer Science, Sreenidhi Institute of Science and Technology, Hyderabad.
