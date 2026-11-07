# Home 3D packs

Furniture packs for [Home 3D](https://github.com/amluto-solutions/home-3d), a floor plan and 3D room planner
for Home Assistant. One folder per pack. All packs are MIT licensed (see `LICENSE`).

Home 3D already ships with these packs and works offline. The copies here let you update a pack without
waiting for a new Home 3D version: Home 3D checks each pack's own `release` number and offers a newer one.

## Packs

### Bedroom & kids

- Pack id: `amluto.bedroom`
- 77 items, release 2, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.bedroom

Beds, kids' furniture and storage for bedrooms and nurseries, modelled for Home 3D from simple shapes. Ships with the app and works offline.

### Decor & plants

- Pack id: `amluto.decor`
- 181 items, release 4, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.decor

Decoration, frames, candles, vases, trays, cushions, throws and plants, modelled for Home 3D from simple shapes. Ships with the app and works offline.

### Household & building

- Pack id: `amluto.household`
- 99 items, release 4, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.household

Household items, architecture (stairs, fireplaces and other building features) and pet gear, modelled for Home 3D from simple shapes. Ships with the app and works offline.

### IKEA UK range

- Pack id: `amluto.ikea-uk`
- 553 items, release 6, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.ikea-uk

IKEA UK bestsellers in their sizes, modelled for Home 3D from simple shapes. Search by the readable name or the IKEA name. Not made or endorsed by IKEA.

### IT & network

- Pack id: `amluto.it`
- 126 items, release 3, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.it

Racks, switches, routers, NAS boxes, access points and UPSs for the cupboard under the stairs or the server room, modelled for Home 3D from simple shapes. Ships with the app and works offline.

### Kitchen & bath

- Pack id: `amluto.kitchen-bath`
- 221 items, release 4, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.kitchen-bath

Kitchen units, appliances and bathroom fittings, modelled for Home 3D from simple shapes. Appliances can be linked to a switch and a power sensor. Ships with the app and works offline.

### Makers

- Pack id: `amluto.makers`
- 143 items, release 3, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.makers

3D printers (FDM and resin), wash and cure stations and workshop kit for makers, modelled for Home 3D from simple shapes. Printers show their progress, chamber light and camera when linked to a printer entity. Ships with the app and works offline.

### Garden & outdoor

- Pack id: `amluto.outdoor`
- 346 items, release 8, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.outdoor

Garden furniture, outdoor items, sport kit and vehicles, modelled for Home 3D from simple shapes. Ships with the app and works offline.

### Garden hardscape & street

- Pack id: `amluto.outdoor-hardscape`
- 262 items, release 2, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.outdoor-hardscape

Garden fences, walls and gates, kerbs, roads and pavements, driveways and street lights in sizes and colours, modelled for Home 3D from simple shapes. Ships with the app and works offline.

### Garden plants & ground

- Pack id: `amluto.outdoor-plants`
- 476 items, release 3, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.outdoor-plants

Grass in several lengths, soils and mulches, raised beds and 50 garden plants in sizes and colours, modelled for Home 3D from simple shapes. Ships with the app and works offline.

### UniFi

- Pack id: `amluto.unifi`
- 196 items, release 3, licence MIT
- Install URL: https://github.com/amluto-solutions/home-3d-packs/tree/main/amluto.unifi

Ubiquiti UniFi gear: Protect cameras, doorbells and sensors, Access readers and hubs, Network access points, and the rack-mounted gateways, switches, NVRs, storage and power. Modelled for Home 3D from simple shapes. Ships with the app and works offline.

## Install a pack

In Home 3D's editor open the Library's **Browse packs** tab, pick a pack and choose **Install**. It lists our
packs and community packs (`index.json`).

Or open **Extensions**, choose **Install from GitHub**, paste a pack's install URL and confirm. Home
Assistant downloads and checks the pack; nothing else is fetched. Pasting the repository URL
(`https://github.com/amluto-solutions/home-3d-packs`) lists the packs and asks for one folder URL.

## Get your pack listed

Made a pack? Add it to `community.json` by pull request and it shows under Browse packs. CI checks every
listed pack: MIT licence, Home 3D's pack check, a unique id, data only. See `CONTRIBUTING.md`.

## Update a pack

The update check compares each installed pack's `release` in its `pack.json` with the one here, so a new
release of one pack does not show as an update for the others.

## Contributing and format

The pack format is described in the Home 3D repository (`docs/packs.md`). These folders are generated from
the packs in Home 3D with `tools/publish_packs.py`; send changes to Home 3D rather than editing them here.

## Trademarks

IKEA is a trademark of Inter IKEA Systems B.V. The IKEA UK pack (amluto.ikea-uk/) names IKEA products only so they can be found; its models are our own work, built from simple shapes. Home 3D is not affiliated with, sponsored by or endorsed by IKEA or Inter IKEA Systems B.V.
