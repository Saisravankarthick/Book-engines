# Book writing engines

Small writing engines for [Book](https://saisravankarthick.github.io/), each trained on the public-domain works of one author. Book downloads one into your browser when you choose "Write with …"; your writing never leaves your device.

| Engine | Folder | Download | Trained on |
|---|---|---|---|
| Mark Twain | `twain/` | 452 MB | works published in his lifetime |

Each engine is Pleias-pico-350m-Preview (Apache-2.0), trained further on one author, stored at 8-bit with a 4-bit embedding table, split into files under 100 MB. Measured on Twain text it never saw, the stored engine scores within 0.1% of the full-size one.

Terms: see [LICENSE](LICENSE) and [NOTICE](NOTICE). Source text: Project Gutenberg (public domain).
