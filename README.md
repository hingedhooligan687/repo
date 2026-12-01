# Uploading the Nano Store files to your repo

These go into your Cydia repo (the one served at https://hingedhooligan687.github.io/repo/),
next to what's already there.

## What's here

| File | Goes to | What it is |
|---|---|---|
| `debs/com.example.nano7_2.9.0_iphoneos-arm.deb` | `debs/` | Nano7 2.9.0, **public build: no music** |
| `debs/com.example.nano7game.test_1.0.0_iphoneos-arm.deb` | `debs/` | The Test Game add-on |
| `nano7/games.json` | `nano7/games.json` | The Nano Store's catalogue |
| `nano7/icons/test.png` | `nano7/icons/test.png` | Test Game's icon in the store |
| `Packages-new-entries.txt` | (paste into `Packages`) | The two new entries for your package index |

## Steps

1. Copy `debs/`, `nano7/games.json` and `nano7/icons/` into the repo.
2. Add the two entries in `Packages-new-entries.txt` to the end of your `Packages` file
   (a blank line between entries), then rebuild `Packages.bz2` and `Packages.gz` from it
   the way you normally do (for example `bzip2 -kf Packages` and `gzip -kf Packages`).
   If you regenerate `Packages` with a script, just run it instead: the entries match what
   `dpkg-scanpackages` writes.
3. Commit and push.
4. **Remove `debs/com.example.nano7_2.3.1_iphoneos-arm.deb` and its entry in `Packages`.**
   That build contains both game songs, so the repo is currently handing them out to anyone.

## Music on your own devices

The public Nano7 has no songs. On your own iPhone / iPod touch, either install the private build
(`Nano7/packages/com.example.nano7_2.9.0_iphoneos-arm.deb`, built without `PUBLIC=1`), or copy
the songs into `/var/mobile/Library/Nano7/Music/Solitaire/` and `.../Music/Maze/`.

## Adding another game later

1. Copy `Nano7Games/TestGame` as a starting point and rename it (bundle name, class, ids).
2. Build its package: `make package FINALPACKAGE=1`.
3. Upload the deb, add its `Packages` entry, and add an entry for it to `nano7/games.json`
   (`package`, `name`, `bundle`, `version`, `icon`, ...). The Nano Store picks it up the next
   time it's opened.
