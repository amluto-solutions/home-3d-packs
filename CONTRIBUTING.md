# Contributing

## Share your own pack

Share it on the packs site: **[packs.home3d.amluto.com](https://packs.home3d.amluto.com)**. There people can see every
item, install the pack with one button and rate it. This repository takes no packs by pull request.

1. **Make the pack.** A pack is a folder with a `pack.json` and one JSON file for each item.
   [Make a pack](https://packs.home3d.amluto.com/help/authors) shows each step, with an example. Every field is
   described in Home 3D's [`docs/packs.md`](https://github.com/amluto-solutions/home-3d/blob/main/docs/packs.md).
2. **Check it.** Run the same check as Home 3D:

   ```
   git clone https://github.com/amluto-solutions/home-3d
   pip install voluptuous
   python home-3d/tools/fp3dpack.py validate path/to/your/pack-folder
   ```

3. **Put it on GitHub.** Use a public repository of your own, with the MIT licence as `LICENSE`.
4. **Add it to the site.** Paste its address on [Add your pack](https://packs.home3d.amluto.com/add).

We look at the first pack of every author ourselves, usually within 3 days. For a new version, raise `release` in
`pack.json` and push. The site finds it by itself. What the site checks is on
[How safety works](https://packs.home3d.amluto.com/safety).

## Change one of our packs

The `amluto.*` folders are made from the packs in the
[Home 3D repository](https://github.com/amluto-solutions/home-3d/tree/main/packs), and so are `README.md`, `NOTICE`,
`LICENSE`, `index.json`, `dist` and `list`. A change made here is lost with the next release. Please open an
[issue](https://github.com/amluto-solutions/home-3d/issues/new/choose) or a pull request there.
