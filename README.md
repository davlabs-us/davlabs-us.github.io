# davlabs-us.github.io

Homepage for [davlabs.us](https://davlabs.us/): a single self-contained `index.html` (no build step) linking to the lab's experiments:

- [Serial Pooper](https://davlabs.us/serial-pooper/): retro office stealth platformer (served from the separate [`serial-pooper`](https://github.com/davlabs-us/serial-pooper) repo's Pages)
- [Getaway Hop](https://davlabs.us/getaway-hop/): retro lane-crossing arcade game (served from the separate [`getaway-hop`](https://github.com/davlabs-us/getaway-hop) repo's Pages)
- [Dopewar](https://davlabs.us/dopewar/): eight-city trading game (built from `dopewar-source/` in this repo)
- [Mail My Letter](https://mailmyletter.davalos62.workers.dev/): online service that prints and mails real letters via USPS

## Dopewar

Play the eight-city game at [davlabs.us/dopewar/](https://davlabs.us/dopewar/).
The game includes Austin and Miami, vehicle upgrades, properties, and local saves.
Saves are stored per browser and website; localhost saves do not transfer automatically.

- `dopewar-source/`: game source copied from the Dopewar project.
- `dopewar/`: compiled production files served by GitHub Pages.

To update the game, sync the latest `src/`, `index.html`, `tsconfig.json`, and dependency
files into `dopewar-source/`, retaining its `build:site` script. With Node.js 22 installed:

```sh
cd dopewar-source
npm ci
npm run build:site
cd ..
git add dopewar-source dopewar
git commit -m "Update Dopewar game"
git push origin main
```

The build runs the game tests, checks TypeScript, and uses `/dopewar/` for asset URLs.
Commit both the source and generated files. GitHub Pages deploys `main` from the
repository root after pushing. The homepage and `CNAME` continue to serve davlabs.us.
