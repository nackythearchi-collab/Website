# niko_builds website

Static site, one brand system:
- `index.html`: **arcloud \\** studio home (films, work, services, contact). Styles in `arcloud.css`. Work films in `work/`.
- `bts.html`: **niko_builds**, the behind-the-scenes side (making-ofs, capabilities, process). `blueprints.html`: prompts + Claude skills. Styles in `site.css` / `site.js`.

- **Library** lives in its own repo and site: https://nackythearchi-collab.github.io/Library (stickers, uploads). This site reads its `manifest.json`.
- **Blueprints** content is `blueprints.json`: add a prompt (result + prompt) or a skill (zip + SKILL.md) as one entry.
- Skills: zips in `skills/`, or linked from their own repo (e.g. Collagemaker).

Hosted on GitHub Pages (https://nackythearchi-collab.github.io/Website). Every push goes live in about a minute.
