# cydia

The static Cydia source at `https://kern0x1b.github.io/cydia/`: built `.deb`s and their index, no tweak source.
GitHub Pages serves `main`, so a push there publishes to devices: only after the owner confirms.

## Build and check

- Add built packages and reindex: `xmake l tools/publish.lua [debs...]`; without arguments it reindexes `debs/`.
  It needs `dpkg-scanpackages`, `gzip` and `bzip2` on `PATH`.
- The whole publish procedure is `.agents/skills/publish-tweak/SKILL.md`.

## Where things go

| Path | Contents |
| --- | --- |
| `debs/` | every published version; old ones are never deleted |
| `Packages`, `Packages.gz`, `Packages.bz2` | generated; never hand-edit. All three are served |
| `Release` | hand-written header; the `MD5Sum`/`SHA1`/`SHA256` blocks are generated |
| `depictions/`, `icons/` | per package; file names follow the `Depiction:` and `Icon:` URLs of its control file |
| `assets/` | full-size artwork the icons are scaled from |
| `CydiaIcon.png` | repository icon: this name, 64x64, at the root |

- Index only through `tools/publish.lua`: `dpkg-scanpackages` without `-m` drops every version but the newest.
- `.nojekyll` stays, so Pages serves the index files unprocessed.
- A commit subject is a plain imperative sentence, no type prefix.
