# Jie Mo publication validation

Version: `0.2.0-rc.1`. Publication packaging date: 2026-12-10.
Visual study date: 2026-09-20; see [the complete study](REPORT.md).

## Installation boundary

- Plugin: `plugins/deconstructive-ink/`.
- Standalone Skill: `plugins/deconstructive-ink/skills/deconstructive-ink/`.
- Skill instructions, recipes, evaluation guide, research links, UI metadata,
  version, and the two referenced calibration PNGs are preserved from the candidate.
- Three unreferenced legacy WebP images are excluded. No workflow points to them.
- Each installation unit includes its license. Plugin-level images are declared
  UI screenshots. Fourteen raw test PNGs, eight prompts, close inspection crops,
  review notes, the gallery and the portable manifest live outside the packages.
- Public records use repository-relative paths and generated-file identifiers;
  local absolute paths, old backups and private conversation records are excluded.

## Scope of the visual evidence

Twelve text-only outputs and two reference explorations were retained byte for byte.
No new generation, medical review, or visual acceptance is claimed for publication.
Camera tests are only partly successful. Muscle fibers and cosmic blotches remain
explicit limitations. Reference-conditioned generation is exploratory.

## Publication checks

- All six marketplace sources pass `python3 -B scripts/check_packages.py`.
- The new ten-file Skill passes the installed official `quick_validate.py`.
- `gh skill install . deconstructive-ink --from-local --dir <temporary-destination>`
  installs the ten-file Skill. Its inventory and resource bytes match the source;
  the installer adds source-tracking frontmatter and normalizes one leading blank line.
- A complete isolated copy of the 14-file plugin retains all file bytes.
- All 14 raw image hashes and eight exact prompt files match the original study.
  One unavailable inspection crop was rebuilt from its recorded rectangle and original PNG.
- Local Markdown dependencies and publication-path scans pass. Public records
  contain no author-machine absolute paths.
- Both theme heroes were inspected at wide and narrow widths. The assembled
  English and Chinese introductions were rendered through GitHub Markdown and inspected.
- Existing plugin content is unchanged. The package checker additionally permits
  the standalone Skill's VERSION file.

## Published-version verification

On 2026-12-10, GitHub CLI resolved `main` to
`20e5c5b737b81c0fc872581862eae8c97f0c6ae9` and installed the documented exact path
into an isolated temporary destination. All ten files were present; resource bytes
and the instruction body matched the source. Package and official Skill validators
passed on the actual remote installation.

The [package workflow](https://github.com/haorantang97/LabArt/actions/runs/48484478563)
passed for that commit. The live GitHub introduction displayed the candidate label,
hero and image content. No global Skill replacement, marketplace installation or
client activation was performed by this publication.
