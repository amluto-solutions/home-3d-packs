# Contributing

## Share your own pack

Share it on the packs site: **[packs.home3d.amluto.com](https://packs.home3d.amluto.com)**. There people can see what is
in it, install it with one button and rate it. This repository takes no packs by pull request.

1. **Make the pack.** A pack is a folder with a `pack.json` and the files of one kind:

   | Kind | In `pack.json` | Next to it | Guide |
   |---|---|---|---|
   | Furniture | nothing extra | one JSON file for each item | [Packs](https://github.com/amluto-solutions/home-3d/blob/main/docs/packs.md) |
   | Styles | `"kind": "style"` | `styles.json` with 1 to 40 styles | [Styles](https://github.com/amluto-solutions/home-3d/blob/main/docs/styles.md) |
   | Language | `"kind": "language"` and `"language": "it"` | `strings.json` with the texts | [Languages](https://github.com/amluto-solutions/home-3d/blob/main/docs/languages.md) |

   You need not write a file for a style or a language. Home 3D 2.0.0 makes the folder for you: open **Extensions** and
   press **Share my styles as a pack** or **Start a language pack**. **Check my pack** in the same place says what to
   change and lets you try the pack at home. To write the files by hand, start from a
   [template](https://github.com/amluto-solutions/home-3d/tree/main/templates). Ids that start with `amluto.` are ours.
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

Two rules catch people out. A style cannot have the name of one of Home 3D's own styles, such as Neon or Cozy. In a
language pack, Home 3D leaves out the texts for locks, alarms, warnings and installing, and shows its own.

## Change one of our packs

The `amluto.*` folders are made from the packs in the
[Home 3D repository](https://github.com/amluto-solutions/home-3d/tree/main/packs), and so are `README.md`, `NOTICE`,
`LICENSE`, `index.json`, `dist` and `list`. A change made here is lost with the next release. Please open an
[issue](https://github.com/amluto-solutions/home-3d/issues/new/choose) or a pull request there.
