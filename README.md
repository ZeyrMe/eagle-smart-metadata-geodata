# Eagle Smart Metadata GeoData

Signed, immutable GeoPack releases for the Eagle Smart Metadata plugin.

## Status

The currently published `geodata-pilot-*` releases validate the distribution
pipeline only. They are prereleases, use a pilot signing key, and are not
configured as the plugin's production catalog. Production clients must pin an
approved production public key and catalog URL.

## Distribution model

- GitHub Releases host versioned `.esmgeo` packages and a signed
  `catalog-v1.json`.
- Release tags and asset URLs are immutable. A changed data set receives a new
  tag and catalog.
- Each catalog entry records the package size and SHA-256 digest.
- The catalog is signed with ECDSA P-256. The plugin verifies the signature,
  package digest, archive limits, manifest, and contained FlatGeobuf data before
  installation.
- GeoPacks are downloaded only when the plugin's privacy and download policy
  allow it. Candidate data sets are never planned for automatic download.

## Releases

See [Releases](https://github.com/ZeyrMe/eagle-smart-metadata-geodata/releases)
for catalogs, signatures, build reports, release manifests, and GeoPack assets.
Every release notes file lists the SHA-256 digest of each published asset.

The first pilot uses Natural Earth administrative level 1 data to exercise
global catalog coverage and the full client import path. It is intentionally
not a production-quality local reverse-geocoding data set.

## Data licensing

GeoPack contents are not relicensed by this repository. Each package includes
the source attribution and license material that applies to its data. Inspect
those files before redistributing a package or deriving another data set from
it.

## Privacy

This repository serves static release assets. GeoPack lookup and reverse
geocoding happen locally in the plugin after download; no photo coordinates,
file paths, person data, or library metadata are sent here.
