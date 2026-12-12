# ArduinoLab-Content

The course content of the Arduino Lab Android app: lessons, tutorials, circuits, parts and their
drawings, boards, kits, experiments and quizzes, published as encrypted 7z archives. The app
downloads them on its first run, keeps them on the device and works offline from then on.

The archives are written by the app's content packer (`./gradlew :tools:content-packer:packContent`
in the app's repository), which also verifies them. The course's sources are not in this
repository.

## Files

| File | Holds |
|---|---|
| `catalog.7z` | the index of the course archive: its version, size and SHA-256 |
| `content.7z` | the course |

Release `v1` carries the same files as `archives/`; the app downloads from the release and falls
back to the raw files of this repository. An update replaces the changed archive and `catalog.7z`
in both places.

Each archive is 7z with LZMA2 and AES-256, headers included, with its own password. The archives
are meant only for the app and are not licensed for any other use. Parts of the course that carry
a licence of their own keep it; the app lists them.
