# AIR Registry

Package registry for the **AIR** package manager (Indent's pip).

## Install
```bash
air install <package>
```

## Available Packages (50)

### AI & Machine Learning
| Package | Description |
|---|---|
| `ai` | AI assistant package (like Python's `openai` SDK) — OpenAI-native `AI.Chat`/`AI.Ask`/`AI.Embed`/`AI.EmbedMany`/`AI.Models`/`AI.Similarity`/`AI.Search`; robust (retries + error handling + `GetLastError`), works with real OpenAI (`SetApiKey`) or local Ollama |

### Core Utilities
| Package | Description |
|---|---|
| `slug` | URL slugification |
| `textwrap` | Text wrapping, filling, centering |
| `roman` | Roman numeral conversion |
| `lev` | Levenshtein string distance |
| `base` | Base conversion (bin/oct/hex, radix 2-36) |
| `diff` | Line-based diff (LCS) and similarity |
| `chunk` | List chunking and sliding windows |
| `search` | Binary and linear search |

### Data Structures
| Package | Description |
|---|---|
| `stack` | LIFO stack (immutable ops) |
| `queue` | FIFO queue (immutable ops) |
| `linkedlist` | Persistent linked list |
| `lru` | LRU cache |
| `heap` | Min-heap |
| `counter` | Count occurrences, most-common items |

### Math & Stats
| Package | Description |
|---|---|
| `stats` | Mean, median, mode, variance, stddev |
| `matrix` | Matrix add, multiply, transpose, identity |
| `vector` | Vector add, dot, magnitude, normalize |
| `fraction` | Fraction (rational) arithmetic |
| `units` | Unit conversion |

### Text & Encoding
| Package | Description |
|---|---|
| `markdown` | Markdown to HTML |
| `htmltable` | HTML table generation |
| `asciitable` | Plain-text table formatting |
| `xml` | Minimal XML parser |
| `yaml` | Minimal YAML-subset parser |
| `jsonptr` | JSON Pointer (RFC 6901) |
| `csv` | CSV parsing and generation |
| `html` | HTML templating & builder |
| `ansi` | ANSI terminal colors |

### Files & Config
| Package | Description |
|---|---|
| `env` | `.env` file loader |
| `config` | INI-style config parser |
| `jsondb` | JSON file database |
| `temp` | Temporary file helpers |
| `filelock` | File-based locking |
| `globx` | Glob pattern matching |
| `mime` | File extension to MIME type |

### System & CLI
| Package | Description |
|---|---|
| `args` | CLI argument parser |
| `logger` | Leveled logging |
| `progress` | Terminal progress bars |
| `timer` | Stopwatch & benchmarking |
| `retry` | Retry with error handling |
| `password` | Password & PIN generation |
| `semver` | Semantic version compare |

### Web & More
| Package | Description |
|---|---|
| `url` | URL encoding/decoding |
| `cookie` | HTTP cookie parse/serialize |
| `colors` | Named colors + hex/RGB |
| `agame` | 2D game helper API (compat shim — merged into `ingame` 2.0: math, entities, collision, tilemaps) |
| `ingame` | PyGame-style 2D game framework v2.0 — write games entirely in Indent: camera, tilemaps (MakeTilemap/DrawTilemap), sprites (DrawSprite), physics (MoveInMap/StepPhysics), ellipse/arc/rotated rects (agame merged in) |
| `discord` | Discord bot library 6.0 — production Bot API (Bot/Command/Ready/Message/Start), slash commands, audit log, voice, modals, paginators, puzzles |

## Adding a Package
1. Add `yourpkg.ind` to `packages/`
2. Compute its hash: `sha256sum packages/yourpkg.ind`
3. Add a line to `packages/index.txt`:
   ```
   yourpkg|./yourpkg.ind|<sha256>|Short description
   ```
4. Commit and push.
