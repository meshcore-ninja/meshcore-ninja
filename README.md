# MeshCore Ninja

An open catalog of the [MeshCore](https://meshcore.io) ecosystem — the regional and national **networks** people run, the LoRa **devices** that join them, the **firmwares** that power them, and the **vendors** who make the hardware. Each entry carries detailed specs, with a compatibility matrix and comparison tools across all collections.

> **MeshCore Ninja is looking for a new maintainer.**
> The catalog is winding down and is no longer being updated. I’m offering the main catalog and the `meshcore.ninja` domain at no charge to someone who will keep the catalog online. The other services are optional. If you’re interested, [comment on the handoff issue](https://github.com/meshcore-ninja/meshcore-ninja/issues/27) and tag @burningtree.

It's a static [SvelteKit](https://kit.svelte.dev) site built from human-readable YAML files under [`data/`](data/). The YAML is validated against JSON Schema and compiled into a single `data.json` that the app consumes.

## Quick start

```bash
npm install
npm run dev        # start the dev server (builds data first)
npm run build      # production build
npm run preview    # preview the production build
```

The optional Go metrics API lives in the separate
[`meshcore-ninja-api`](https://github.com/meshcore-cz/meshcore-ninja-api)
repository. When working with both repos side by side, run it from
`../meshcore-ninja-api`:

```bash
cd ../meshcore-ninja-api
make run           # run the API against ../meshcore-ninja/data
```

## Working with the data

All content lives as YAML under [`data/`](data/):

- `networks/` — organized regional/national MeshCore meshes and how to join them
- `devices/` — supported LoRa hardware
- `firmwares/` — the reference build plus community and custom MeshCore firmwares
- `vendors/` — hardware/firmware vendors
- `compatibility/` — which firmwares run on which devices
- `globals.yaml` — shared definitions (node roles, MCU/radio catalogs, etc.)

```bash
npm test           # validate all YAML against JSON Schema + referential checks
npm run build:data # regenerate data.json and static/schema/*.json
```

Run `npm test` after every data change. Before authoring or editing data, read [`data/RULES.md`](data/RULES.md) (the authoring guide) and [`data/SCHEMA.md`](data/SCHEMA.md) (the field reference). Machine-readable contracts live in [`schema/`](schema/).

## Releases

MeshCore Ninja uses calendar versioning:

- `YYYY` — release year
- `M` — release month, without leading zero
- `PATCH` — release number within that month, starting at `0`

Examples: `2026.6.0`, `2026.6.1`, `2026.7.0`.

Releases are cut from `main` with a clean, up-to-date working tree:

```bash
make release VERSION=v2026.6.0
```

The release helper bumps `package.json` / `package-lock.json`, runs checks,
commits the version bump, creates an annotated tag, and pushes the branch + tag.
Tag pushes create a GitHub release for the web catalog. The API image is built
and published from the separate `meshcore-ninja-api` repository.

## Contributing

Edits are made by changing the YAML files in `data/`. See [`AGENTS.md`](AGENTS.md) for repo conventions and [`data/RULES.md`](data/RULES.md) for the authoring guide. Spotted something wrong or missing? [Open an issue or PR](https://github.com/meshcore-cz/meshcore-index) — corrections of any size are welcome.

> By contributing database content, you agree to dedicate your contribution to the public domain under CC0 1.0 Universal, and confirm that you have the right to do so. Please don't submit copyrighted descriptions, photographs or logos — link to the source or supply your own.

## Licensing

The MeshCore Ninja database — device, firmware, application, network and compatibility data, schemas, and generated data exports — is dedicated to the public domain under [CC0 1.0 Universal](data/LICENSE). The application source code (`src/`, `scripts/`) is licensed under the [MIT License](LICENSE).

Third-party names, trademarks, logos, photographs and other assets remain the property of their respective owners and are not covered by the CC0 dedication unless explicitly stated otherwise. See [`LICENSES.md`](LICENSES.md) for the full breakdown.
