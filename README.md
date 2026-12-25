### Feature

*Why shall you choose easy-ai-dev?*

- Simple enough to fully control: A single Dockerfile to build with, bundled with clean startup `zsh` and `vim` configurations
- Versatile tech stack: Off-the-shelf support for a wide range of AI agents and languages in addition to handy modern TUI gadgets

### Start From Here

- **Build:** `docker build [--build-arg ...] -t ai-dev[:{tag}] .`
- **Run:** `docker run -it --rm --privileged ai-dev[:{tag}]`

### Build Arguments

Five build args control what goes into the image: `TIER` (cozy preset), `TUI` (interactive/headless tool set), `LANGS` (languages), `AGENTS` (agents), and `TOOLS` (extra dev tools)

`TIER` seeds defaults for the other three; Explicit args merge on top of the tier; `TUI` overrides, `LANGS`/`AGENTS`/`TOOLS` append, and every list is deduplicated before installation:

| TIER | TUI | LANGS | AGENTS | TOOLS |
| - | - | - | - | - |
| `full` (default) | 1 | all | all | — |
| `pro` | 1 | python tsc go rust sql lua clojure lisp zig r | fx forgecode codex opencode pi crush jcode cline kilo omp | — |
| `default` | 1 | python tsc go rust sql | fx forgecode codex opencode pi | — |
| `lite` | 0 | python tsc | fx | — |
| (empty) | 0 | — | — | — |

- `TUI={0|1}` — With `1`, the modern interactive tool set is installed; With `0`, only the bare essentials
- `LANGS` — Comma separated language tokens; See `LANGUAGE.md`
- `AGENTS` — Comma separated agents; See `USERAGENT.md`
- `TOOLS` — Comma separated extra dev tools; See `EXTOOL.md`

*Examples*

```sh
docker build -t ai-dev -t ai-dev:full .
docker build --build-arg TIER=lite -t ai-dev:lite . 
docker build --build-arg TIER= -t ai-dev:bare . 
docker build --build-arg TIER=default --build-arg LANGS=lisp,zig -t ai-dev:custom-langs .
docker build --build-arg TIER=default --build-arg AGENTS=crush,cline -t ai-dev:custom-agents . 
docker build --build-arg TIER=lite --build-arg TUI=1 -t ai-dev:lite-tui .
docker build --build-arg TOOLS=cuda@13.4.2 -t ai-dev:cuda .
```

*Notes*

1. `perl`, `c`, `c++`, `ruby` and `fortran` are always available; BTW, `ruby` is Homebrew's launcher
2. For convenience, DeepSeek is assumed to be the provider for all agents
