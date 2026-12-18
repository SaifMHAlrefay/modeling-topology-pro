# Modelling and Topology

**Clean production geometry: hard-surface, subD topology, sculpt and retopology, AI-mesh clean-up, with validation and hard-surface stack scripts.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(3D modelling). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Scripts tested against Blender 5.2 LTS.

## What's inside

```
modeling-topology-pro/
├── SKILL.md        # when to use it, method, rules (loaded first)
├── scripts/        # small standard-library Python calculators (run with --help)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/hard-surface.md` | Hard-surface |
| `references/sculpt-retopo.md` | Sculpting and retopology |
| `references/sources.md` | Sources |
| `references/stylised-lowpoly.md` | Stylised and low-poly |
| `references/subd-topology.md` | Subdivision topology patterns |

| Script | What it does |
|---|---|
| `scripts/bevel_weighted.py` | Hard-surface modifier stack (non-destructive): angle-limited Bevel with harden normals, then |
| `scripts/decimate_report.py` | Preview triangle counts for several Decimate ratios (temporary modifier, removed afterwards), |
| `scripts/mesh_validate.py` | Mesh validation: n-gons, non-manifold edges, loose verts/edges, zero-area faces, inconsistent |
| `scripts/symmetry_check.py` | Symmetry check: fraction of vertices that have a mirror partner across an axis (local space), |

Every script uses only the Python standard library, makes no network calls and has a `--selftest` flag.

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/modeling-topology-pro ~/.claude/skills/modeling-topology-pro
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/modeling-topology-pro .claude/skills/modeling-topology-pro
```

**Claude.ai / Claude desktop app**: download [`dist/modeling-topology-pro.skill`](dist/modeling-topology-pro.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Validate this mesh for n-gons and non-manifold edges.

> Set up a bevel + weighted normal hard-surface stack.

> What decimate ratio fits a 20k triangle budget?

> Fix pinching on this subdivided surface.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 Saif Alrefay
