# Mekanism for Marrow

An unofficial port of [Mekanism](https://github.com/mekanism/Mekanism) to [Marrow](https://github.com/MarrowMC/marrow), written in Blood, for Minecraft 1.7.10, 1.21.1 and 26.1.2. It is not made or supported by the authors of Mekanism.

The mod was developed inside Marrow. Its full history from there, 76 commits, is on the branch [`marrow-history`](https://github.com/MarrowMC/mekanism/tree/marrow-history).

## Build and test

You need a Marrow checkout next to this one and its `marrow` command on your path.

```sh
marrow test . --sdk ../marrow
MARROW_SDK=../marrow marrow fuse --compile . --mc 26.1.2 -o mekanism.clot
```

## License

The original is MIT. See [`LICENSE`](LICENSE), [`ATTRIBUTION.md`](ATTRIBUTION.md), [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
