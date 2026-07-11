# AISKILL-orchestra-research_ai-research-skills-FLASH-ATTENTION

**Flash Attention - Fast Memory-Efficient Attention** — Optimizes transformer attention with Flash Attention for 2-4x speedup and 10-20x memory reduction. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

TODO: author a synopsis by hand before packaging -- never auto-extracted from source content. Recommended structure: what it does, when to reach for it, and why to trust this package (see the .aiskill spec's synopsis field). When converting a batch or cherry-picked list, every skill gets this same placeholder -- write each one's real synopsis afterward, same as capabilities/permissions.

| | |
|---|---|
| Version | `1.0.0` |
| License | `MIT` |
| Author | Xamtastic |
| Homepage | https://openaiskillpackage.com/ |
| Spec | [Open AI Skill Package Specification](https://openaiskillpackage.com/) |

---

## What This Skill Does

Optimizes transformer attention with Flash Attention for 2-4x speedup and 10-20x memory reduction. Upgraded from a skill originally authored by @Orchestra-Research on GitHub. Upgraded from a skill originally authored by [@Orchestra-Research](https://github.com/Orchestra-Research) on GitHub — see **Origin** below for the full provenance trail.

---

## Prerequisites

Before using this skill, ensure the following are available in the AI agent's environment:

- Python 3.8 or later
- [Add any pip packages, e.g. `pip install pyyaml weasyprint`]
- [Add any system tools, e.g. `git`, `gh` CLI]

---

## Quick Start

1. Download `FLASH-ATTENTION-1.0.0.aiskill` from the [Releases](https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-FLASH-ATTENTION/releases) page
2. Give your AI agent the following prompt:

```
Using the Skill Package at /path/to/FLASH-ATTENTION-1.0.0.aiskill,
[describe what you want the skill to do]
```

---

## Skill Archive Contents

```
FLASH-ATTENTION-1.0.0.aiskill  (ZIP archive)
├── manifest.yaml          # identity & metadata
├── SYSTEM.md               # verification protocol (invariant)
├── SKILL.md               # AI entry point — execution instructions
├── README.md              # this file — byte-identical to the repo-root copy
├── CHANGELOG.md           # version history
├── LICENSE.txt            # original author's license, preserved
├── checksums.yaml         # SHA-256 integrity hashes
└── assets/
    ├── references/

```

---

## Origin

This package is a **converted** skill — not originally authored for the `.aiskill` format. Converted per the `.aiskill` v2.3.0 spec's [provenance rules](https://openaiskillpackage.com/#provenance):

- **Original repository:** [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs)
- **Original skill path:** `10-optimization/flash-attention`
- **Converted:** 2026-07-11
- **Original license:** MIT (preserved unchanged, not re-licensed)

The `.aiskill`-specific files (`manifest.yaml`, `SYSTEM.md`, this README's packaging sections, `checksums.yaml`) were added during conversion. The skill's actual instructions (`SKILL.md`) and reference material are the original author's content, unmodified beyond format conversion (YAML frontmatter → `manifest.yaml`, directory renames per `manifest.yaml`'s `source_*` fields, and `assets/`-prefixed path references).

---

## Development Workflow

To modify and repackage this skill:

```bash
# 1. Clone the source
git clone https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-FLASH-ATTENTION.git
cd AISKILL-orchestra-research_ai-research-skills-FLASH-ATTENTION

# 2. Edit skill files in skill/
#    - skill/SKILL.md       — execution instructions
#    - skill/assets/        — scripts, references, templates

# 3. Run tests, if any (must pass before packaging)
python3 -m pytest skill/assets/tests/ -v

# 4. Package
python3 skill/assets/scripts/pack.py \
  --skill-dir skill/ \
  --dist-dir dist/

# 5. Bump version in skill/manifest.yaml, update skill/CHANGELOG.md

# 6. Commit, tag, and release
git add -A
git commit -m "feat: FLASH-ATTENTION v[NEW-VERSION]"
git push origin main
git tag v[NEW-VERSION]
git push origin v[NEW-VERSION]
gh release create v[NEW-VERSION] dist/FLASH-ATTENTION-[NEW-VERSION].aiskill \
  --title "v[NEW-VERSION]" --notes "..."
```

---

## Version History

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## License

MIT — original license from [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs), preserved unchanged. See [LICENSE](LICENSE).

---

## Contact

**Xamtastic**
For questions or issues with this conversion, open an issue on [GitHub](https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-FLASH-ATTENTION). For questions about the original skill content, see the [original repository](https://github.com/Orchestra-Research/AI-Research-SKILLs).
