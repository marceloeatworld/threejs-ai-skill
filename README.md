# three.js AI Skill

Auto-updated [three.js](https://threejs.org/) documentation for AI coding assistants.

Uses the open [Agent Skills](https://agentskills.io) standard (SKILL.md). Works with **33+ AI coding assistants** including Claude Code, Cursor, Windsurf, GitHub Copilot, OpenAI Codex, Gemini CLI, Amp, OpenCode, Cline, Aider, Goose, Roo Code, and [many more](https://agentskills.io/clients).

References are **auto-generated** daily from the official [three.js repository](https://github.com/mrdoob/three.js) via GitHub Actions. The script follows the latest release tag on its own: when r188 ships, the next run switches to it.

## Install

### Quick start

Clone into whichever directory your AI tool reads context from:

```bash
# Cursor
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .cursor/skills/threejs

# Windsurf
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .windsurf/skills/threejs

# GitHub Copilot
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .github/skills/threejs

# Cline
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .cline/skills/threejs

# Claude Code (global, all projects)
git clone https://github.com/marceloeatworld/threejs-ai-skill.git ~/.claude/skills/threejs

# Claude Code (project-local)
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .claude/skills/threejs

# OpenCode
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .opencode/skills/threejs

# Aider
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .aider/skills/threejs

# Amp
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .amp/skills/threejs

# Gemini CLI
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .gemini/skills/threejs

# OpenAI Codex
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .agents/skills/threejs

# Cross-agent standard (works with any Agent Skills compatible tool)
git clone https://github.com/marceloeatworld/threejs-ai-skill.git .agents/skills/threejs
```

### With the install script

```bash
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/threejs-ai-skill/main/install.sh | bash -s -- --claude
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/threejs-ai-skill/main/install.sh | bash -s -- --cursor
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/threejs-ai-skill/main/install.sh | bash -s -- --windsurf
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/threejs-ai-skill/main/install.sh | bash -s -- --copilot
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/threejs-ai-skill/main/install.sh | bash -s -- --opencode
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/threejs-ai-skill/main/install.sh | bash -s -- --amp
curl -fsSL https://raw.githubusercontent.com/marceloeatworld/threejs-ai-skill/main/install.sh | bash -s -- --custom /path/you/want
```

Run `./install.sh --help` for all options.

## Update

```bash
git -C <install-path> pull
```

GitHub Actions refreshes the references every day, so `git pull` gets you the current docs.

## What it covers

| Category | Topics |
|----------|--------|
| **API reference** | All 830+ classes and modules, core and addons, one Markdown page each, with the import path for every addon |
| **Renderers** | WebGLRenderer, WebGPURenderer with its WebGL 2 fallback, the full TSL (three.js shading language) guide and function reference, compute shaders |
| **Scene basics** | Installation, import maps, scene graph, cameras, lights, shadows, fog, backgrounds, render targets |
| **Assets** | Geometries, custom BufferGeometry, materials, textures, color management, glTF, Draco, KTX2 |
| **Animation and input** | Animation system, picking and raycasting, OrbitControls, TransformControls, HTML labels |
| **Performance** | Instancing, merging, render on demand, disposing GPU memory, OffscreenCanvas, post-processing |
| **WebXR and games** | VR setup, XR selection, game structure, physics engines |

The three.js source code and the examples are not copied. `SKILL.md` tells the AI how to fetch a page for another release, the migration guide, or an official example when it needs one.

## How it works

```
User asks about three.js
        |
        v
AI reads the matching manual page or API page from references/
        |
        v
Needs another release? -> fetch docs/pages/<Class>.html.md for that tag from raw.githubusercontent.com
        |
        v
Answer with code for the release in references/.docs-version
```

`SKILL.md` acts as a routing table: it maps topics to reference files and gives URL patterns for live fetching. It also carries a short quick reference with a table of outdated patterns (global `THREE` from a script tag, `THREE.Geometry`, `outputEncoding`, `Clock`), because a lot of three.js code online predates ES modules and WebGPU.

What `references/` holds:

- `api/`: the Markdown API pages that three.js itself publishes in `docs/pages/*.html.md`, unchanged except for a comment header with the source URL, release, commit and license
- `manual/`: the manual pages from `manual/pages/*.html`, converted to Markdown with pandoc. Code blocks become fenced blocks and site links become full `threejs.org` URLs; the text stays as written
- `llms.txt` and `llms-full.txt`: the official LLM guidelines, examples and TSL guide, copied as they are
- `api/INDEX.md` and `manual/INDEX.md`: generated lists of every class and every manual page

## How references stay up to date

A [GitHub Actions workflow](.github/workflows/update-references.yml) runs daily:

1. Finds the latest release tag (`r187`, `r188`, ...) of `mrdoob/three.js`
2. Sparse-clones that tag with only the documentation files
3. Copies the API pages, converts the manual pages, copies the LLM files and writes the indexes
4. Fails if any page that `SKILL.md` links to has disappeared upstream, so the routing table never points at missing files
5. If anything changed, commits and pushes

You can also regenerate manually (needs `git`, `jq` and `pandoc`):

```bash
bash scripts/generate-references.sh
THREE_REF=r186 bash scripts/generate-references.sh   # pin an older release
```

## Structure

```
threejs-ai-skill/
├── SKILL.md                              # Main instruction file (topic -> reference map)
├── install.sh                            # Multi-tool install script
├── scripts/
│   └── generate-references.sh            # Fetches three.js docs and generates references
├── .github/workflows/
│   └── update-references.yml             # Daily auto-update from mrdoob/three.js
└── references/                           # Auto-generated from mrdoob/three.js
    ├── .docs-version                     # Release, commit and date tracker
    ├── llms.txt                          # Official LLM guidelines
    ├── llms-full.txt                     # Guidelines, full examples and the TSL guide
    ├── api/                              # 830+ API pages, INDEX.md lists them
    └── manual/                           # 60 manual pages, INDEX.md lists them by section
```

## Compatibility

Built on the open [Agent Skills](https://agentskills.io) standard (SKILL.md). Compatible with [33+ AI coding tools](https://agentskills.io/clients):

| Tool | Install path |
|------|-------------|
| **Cross-agent standard** | `.agents/skills/threejs` |
| Claude Code (global) | `~/.claude/skills/threejs` |
| Claude Code (project) | `.claude/skills/threejs` |
| Cursor | `.cursor/skills/threejs` |
| Windsurf | `.windsurf/skills/threejs` |
| GitHub Copilot / VS Code | `.github/skills/threejs` |
| OpenAI Codex | `.agents/skills/threejs` |
| Gemini CLI | `.gemini/skills/threejs` |
| Amp | `.amp/skills/threejs` |
| OpenCode | `.opencode/skills/threejs` |
| Cline | `.cline/skills/threejs` |
| Aider | `.aider/skills/threejs` |
| Goose | `.goose/skills/threejs` |
| Roo Code | `.roo/skills/threejs` |

For tools not listed, clone into whichever directory your tool reads context/rules from.

## Examples

```
> Load a glTF model with Draco compression and play its first animation
> Port this ShaderMaterial to a TSL node material for WebGPURenderer
> Why are my textures washed out?
> Render 50,000 trees without killing the frame rate
> How do I free GPU memory when I swap levels?
> Click on a mesh and highlight it
> Set up an import map for three.js without a bundler
> Add bloom to my scene with WebGPURenderer
```

## License and credits

- [three.js](https://threejs.org/) by mrdoob and the [three.js authors](https://github.com/mrdoob/three.js/graphs/contributors)
- The files in `references/` come from [mrdoob/three.js](https://github.com/mrdoob/three.js) and are licensed under the [MIT License](https://github.com/mrdoob/three.js/blob/dev/LICENSE). Each file names its source, release and commit in a comment header at the top.
