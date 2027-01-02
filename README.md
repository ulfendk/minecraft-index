# Minecraft mods

The index of our Minecraft add-ons and mods: **https://ulfendk.github.io/minecraft-index/** ([dansk](https://ulfendk.github.io/minecraft-index/da/)).

| Mod | Repository |
| --- | --- |
| Prehistoric Dinosaurs | [minecraft-dinosaurs](https://github.com/ulfendk/minecraft-dinosaurs) |
| Safari Animals | [minecraft-safari-animals](https://github.com/ulfendk/minecraft-safari-animals) |
| Werewolves | [minecraft-werewolfs](https://github.com/ulfendk/minecraft-werewolfs) |
| Security Gear | [minecraft-security-gear](https://github.com/ulfendk/minecraft-security-gear) |
| Realistic Hunting | [minecraft-hunting](https://github.com/ulfendk/minecraft-hunting) |
| Construction Machines | [minecraft-machines](https://github.com/ulfendk/minecraft-machines) |
| Rockets | [minecraft-rockets](https://github.com/ulfendk/minecraft-rockets) |
| Scouts | [minecraft-scouts](https://github.com/ulfendk/minecraft-scouts) |
| Flights | [minecraft-flights](https://github.com/ulfendk/minecraft-flights) |
| Sea Life | [minecraft-aquatic](https://github.com/ulfendk/minecraft-aquatic) |
| Birds of Prey | [minecraft-birds-of-prey](https://github.com/ulfendk/minecraft-birds-of-prey) |
| Amusement Park | [minecraft-amusement-park](https://github.com/ulfendk/minecraft-amusement-park) |
| Lava Guns | [minecraft-lavagun](https://github.com/ulfendk/minecraft-lavagun) |
| Ice Age Animals | [minecraft-iceage-animals](https://github.com/ulfendk/minecraft-iceage-animals) |
| Laser Tag | [minecraft-laser-tag](https://github.com/ulfendk/minecraft-laser-tag) |
| Elemental Monsters | [minecraft-monsters](https://github.com/ulfendk/minecraft-monsters) |
| Star Knights | [minecraft-star-knights](https://github.com/ulfendk/minecraft-star-knights) |
| Pirates | [minecraft-pirates](https://github.com/ulfendk/minecraft-pirates) |
| Mechatronics | [minecraft-mechatronics](https://github.com/ulfendk/minecraft-mechatronics) |
| Christmas | [minecraft-christmas](https://github.com/ulfendk/minecraft-christmas) |
| Vikings | [minecraft-vikings](https://github.com/ulfendk/minecraft-vikings) |
| Knights & Castles | [minecraft-medieval](https://github.com/ulfendk/minecraft-medieval) |
| Home Sweet Home | [minecraft-home-appliances](https://github.com/ulfendk/minecraft-home-appliances) |
| Ancient Egypt | [minecraft-ancient-egypt](https://github.com/ulfendk/minecraft-ancient-egypt) |
| Africa | [minecraft-africa](https://github.com/ulfendk/minecraft-africa) |
| Military | [minecraft-military](https://github.com/ulfendk/minecraft-military) |
| RC Cars | [minecraft-rccars](https://github.com/ulfendk/minecraft-rccars) |
| Street Food | [minecraft-foods](https://github.com/ulfendk/minecraft-foods) |

## Server

[minecraft-server-with-mods](https://github.com/ulfendk/minecraft-server-with-mods) has Bedrock and Java (Fabric) server images with every mod in `mods.json`, rebuilt daily, with a server generator on its site: **https://ulfendk.github.io/minecraft-server-with-mods/**. A new mod in `mods.json` is picked up by the next image build.

## Adding a mod
1. Add an entry to `mods.json` (name, summary and highlights in English and Danish, the repo, a banner gradient, and whether the mod has its own Pages site yet).
2. Put its 256×256 pack icon in `img/`.
3. Give the mod's own site the shared template (see below).
4. Push to `main`. The Pages workflow builds the site with `node tools/build.mjs` (output in `_site/`) and deploys it.

The latest release of each mod is looked up when the site is built, daily, and again in the browser.

## Mod sites
Every mod has its own Pages site, built in its own repo, and all of them share one template, so together with this index they read as one site:

- **Top bar:** "← All our mods" back to this index (the Danish page links to `/minecraft-index/da/`) and the language switch.
- **Hero:** pack icon, name, tagline, download buttons for Bedrock and Java, the "Which one do I need?" box and the latest version.
- **Install:** numbered steps for Bedrock and for Java, a server note, and how to upgrade to a new version.
- **Content:** the mod's own sections (creatures, gear, items, features).
- **Footer:** source code and issues, the not-affiliated-with-Mojang line, and the link back to this index.

The page looks up the latest release in the browser, and reloads itself when the site is redeployed with a new `version.json`. Each mod keeps its own colours as CSS variables on `:root`, with a dark variant.

The generator is `tools/site.mjs`, with the website texts in English and Danish in `src/i18n.mjs`. Prehistoric Dinosaurs is the exception: its generator is TypeScript, `tools/site/build-site.ts`, with the texts in the same file. To start a new mod's site, copy `tools/site.mjs` and the website part of `src/i18n.mjs` from [minecraft-werewolfs](https://github.com/ulfendk/minecraft-werewolfs) (the smallest one) and replace the content sections.

## Support

If you enjoy our mods, you can support us on [GitHub Sponsors](https://github.com/sponsors/ulfendk) or [Buy Me a Coffee](https://buymeacoffee.com/ulfendk).
