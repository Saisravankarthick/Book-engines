# Book writing engines

Small writing engines for [Book](https://saisravankarthick.github.io/), each trained on the public-domain works of one author. Book downloads one into your browser when you choose "Write with …"; your writing never leaves your device.

Engines share one base and add a small per-author add-on. Book downloads the base once, then only the add-on for each author you choose. `engines.json` lists every file.

| Engine | Folder | Download |
|---|---|---|
| Shared base (needed once) | `base/` | 367 MB |
| Mark Twain (works published in his lifetime) | `twain/` | 25 MB |
| Rabindranath Tagore (his own English translations) | `tagore/` | 25 MB |
| William Shakespeare | `shakespeare/` | 25 MB |
| Oscar Wilde | `wilde/` | 25 MB |
| Edgar Allan Poe | `poe/` | 44 MB |
| Charles Dickens | `dickens/` | 25 MB |

The base is Pleias-pico-350m-Preview (Apache-2.0), stored at 8-bit in blocks of 128, with one vocabulary table serving both input and output. Each add-on holds a low-rank summary of how training on that author changed the weights, stored at 4-bit in blocks of 32 (measured as good as 16-bit on held-out text); together they keep about 83-90% of each engine's measured improvement on text it never saw. Files are under 100 MB each.

Terms: see [LICENSE](LICENSE) and [NOTICE](NOTICE). Source text: Project Gutenberg (public domain).
