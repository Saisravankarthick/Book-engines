# Book writing engines

Small writing engines for [Book](https://saisravankarthick.github.io/), each trained on the public-domain works of one author. Book downloads one into your browser when you choose "Write with …"; your writing never leaves your device.

Engines share one base and add a small per-author add-on. Book downloads the base once, then only the add-on for each author you choose. `engines.json` lists every file.

| Engine | Folder | Download |
|---|---|---|
| Shared base (needed once) | `base/` | 456 MB |
| Mark Twain (works published in his lifetime) | `twain/` | 78 MB |
| Rabindranath Tagore (his own English translations) | `tagore/` | 78 MB |
| William Shakespeare | `shakespeare/` | 78 MB |
| Oscar Wilde | `wilde/` | 78 MB |
| Edgar Allan Poe | `poe/` | 137 MB |
| Charles Dickens | `dickens/` | 78 MB |

The base is Pleias-pico-350m-Preview (Apache-2.0), stored at 8-bit with a 4-bit embedding table. Each add-on holds a low-rank summary of how training on that author changed the weights; together they keep about 76-90% of each engine's measured improvement on text it never saw. Files are under 100 MB each.

Terms: see [LICENSE](LICENSE) and [NOTICE](NOTICE). Source text: Project Gutenberg (public domain).
