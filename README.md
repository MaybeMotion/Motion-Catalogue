# Motion-Catalogue

The app list for **MotionHub**, the home of the Motion apps. Every MotionHub
reads `catalogue.json` from here (at start-up and every 4 hours) to know which
Motion apps exist, their latest versions, and where to download them.

```
catalogue.json            the list (format: schema 1)
catalogue.json.minisig    its signature, once signing is set up
icons/                    one square PNG per app (256 px+, transparent background)
screenshots/              shown on each app's page in MotionHub
```

Adding an app or a new version is just an edit here: no MotionHub rebuild.
The step-by-step guide and the full format are in the MotionHub repo:
`docs/CATALOGUE.md` (adding an app) and `docs/SIGNING.md` (signing releases).

Short version for a new release:

1. Publish the app's GitHub release (zip + `.minisig`).
2. `motion-sign release <zip> --url <download url>` prints the entry: paste it
   into the app's `latest` and add a `changelog` line.
3. `motion-sign catalogue catalogue.json`, then commit and push
   `catalogue.json` and `catalogue.json.minisig` together.

Changing an icon or screenshot? Use a new file name: MotionHub caches images by name.
