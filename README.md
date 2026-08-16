# monolith-debian

Debian packaging for [monolith](https://github.com/Y2Z/monolith),
published to the [pkg.haus](https://pkg.haus) APT archive.

## Install

Follow the installation instructions on [pkg.haus](https://pkg.haus), then run:

```bash
sudo apt install monolith
```

## Building locally

```bash
docker run --rm -v "$PWD:/target" -w /target ghcr.io/pkghaus/deb-builder:trixie
```

Packages land in `debs/`. Build for another suite by swapping the image
tag (`testing` or `unstable`).

## Release

* add a new entry in `debian/changelog`
* update `VERSION` in `package.conf` to the upstream tag
* create a tag matching the Debian package version (`vX.Y.Z-N`) - CI
  validates the build on every suite and architecture; the pkg.haus
  archive ingest builds and publishes it

## License

```
The packaging in this repository follows the upstream dedication:
released under CC0 1.0 Universal. See LICENSE for the full text.
```

## Buy us a coffee?

If you feel like buying us a coffee (or a beer?), donations are welcome:

```
BTC : bc1qq04jnuqqavpccfptmddqjkg7cuspy3new4sxq9
DOGE: DRBkryyau5CMxpBzVmrBAjK6dVdMZSBsuS
ETH : 0x2238A11856428b72E80D70Be8666729497059d95
LTC : MQwXsBrArLRHQzwQZAjJPNrxGS1uNDDKX6
```
