# niko_builds website

Static site: home (`index.html`) and Blueprints (`blueprints.html`). Shared look in `site.css` / `site.js`.

- **Library** lives in its own repo and site: https://librarycollage.netlify.app (stickers, uploads). This site reads its `manifest.json`.
- **Blueprints** content is `blueprints.json`: add a prompt (result + prompt) or a skill (zip + SKILL.md) as one entry.
- Skills: zips in `skills/`, or linked from their own repo (e.g. Collagemaker).

Deploy: Netlify, linked to this repo, no build command. Every push goes live.
