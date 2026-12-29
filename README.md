# Mekanism for Marrow

An unofficial port of [Mekanism](https://github.com/mekanism/Mekanism) to [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 26.4.1. It is not made or supported by the authors of Mekanism.

The mod was developed inside Marrow. Its full history from there, 76 commits, is on the branch [`marrow-history`](https://github.com/MarrowMC/mekanism/tree/marrow-history).

## Build and test

You need a Marrow checkout (or SDK) next to this one and its `marrow` command on your path.

Run the tests directly from a clean checkout:

```sh
marrow test . --sdk ../marrow
```

### Stage upstream assets and data before fusing

This repository only checks in Marrow-specific overrides under `assets/` and `data/` (see [`import.bcfg`](import.bcfg)). The full upstream models, textures, blockstates, language files, sounds, recipes, tags, and parent advancements are published separately as `mekanism-assets-*.zip` on [GitHub Releases](https://github.com/MarrowMC/mekanism/releases/latest). Fusing a bare checkout succeeds, but Minecraft logs missing block model warnings (for example `mekanism:block/nothing`). Staging `assets/` alone is also incomplete: the checked-in advancement overrides under `data/mekanism/advancement/` depend on parent advancements (such as `mekanism:materials` and `mekanism:basic_control_circuit`) shipped under `data/` in the archive.

Before running `marrow fuse`, download the published asset archive and extract both `assets/` and `data/` without overwriting checked-in files (`unzip -n`). Do not commit the extracted files:

```sh
gh release download --repo MarrowMC/mekanism --pattern 'mekanism-assets-*.zip' --dir ../mekanism-assets
unzip -q -n ../mekanism-assets/mekanism-assets-*.zip 'assets/*' 'data/*' -d .
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.4.1 -o mekanism.clot
```

When fusing multiple mods from a shared `mods/` directory, stage each mod's `assets/` and `data/` the same way before running `marrow fuse --compile mods`.

To import from the upstream `Mekanism` and `MekanismGenerators` JARs instead of using the release archive, run `marrow import-assets` with [`import.bcfg`](import.bcfg) and pass the result with `--merge-clot`:

```sh
marrow import-assets . path/to/Mekanism-1.21.1-10.7.19.85.jar \
  --extra-jar path/to/MekanismGenerators-1.21.1-10.7.19.85.jar \
  -o ../mekanism-assets.clot
MARROW_SDK=../marrow marrow fuse --compile . --merge-clot ../mekanism-assets.clot --mc 26.4.1 -o mekanism.clot
```

## License

The original is MIT. See [`LICENSE`](LICENSE), [`ATTRIBUTION.md`](ATTRIBUTION.md), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
