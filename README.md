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

## Agent 451

`agent451/` holds Book's helper, 451: it reads what you ask in your own words and proposes changes in Book (new books, paper, covers, chapters, turning pages), which you approve before anything happens. It is optional, downloaded once (about 460 MB) when you turn it on, and runs in your browser; nothing you ask leaves your device. `agent451/agent451.json` lists its files; each version lives in its own folder (`v1/`).

It is Qwen3-0.6B (Apache-2.0) further trained on examples written for Book, merged, with its layers stored at 4-bit (blocks of 32) and its vocabulary table at 8-bit (blocks of 128). On Book's 99-request test the full-precision model passes 55; this browser build a little fewer, so Book always shows the plan first. Better versions will follow.

### 451's command reader

`agent451/reader/` holds the part of 451 that does things: a small model (23 MB) that reads a request in one pass, in a few milliseconds, and says which actions are meant, which settings were chosen and which words are names or numbers. Book then builds the plan, copies names from your own words, matches book titles to your real books, and asks whenever something is missing or unsure. It is all-MiniLM-L6-v2 (Apache-2.0) with three small output layers, further trained on requests written for Book, stored at 8-bit. Version 2 (`agent451/reader/v2/`) adds two-colour covers ("navy cover with gold writing") and on/off said either way ("no more serial numbers"); on a test set written before its last training round it got 30 of 30 requests exactly right, and version 1's test set 42 of 43. Each version has its own folder and is never changed after it is published. `agent451/reader.json` lists which one Book uses.

## Tell (speech to text)

`voice/` holds Tell's speech recogniser: Whisper base.en by OpenAI (MIT), as the 8-bit ONNX conversion by Hugging Face's onnx-community, unchanged (77 MB). It is downloaded once when Tell is first used and runs in the browser; what you say never leaves your device. `voice/voice.json` lists its files.

Terms: see [LICENSE](LICENSE) and [NOTICE](NOTICE). Source text: Project Gutenberg (public domain).
