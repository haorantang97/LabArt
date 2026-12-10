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

Remote installation is checked after the default-branch push. No global Skill
replacement, marketplace installation or client activation is performed by this publication.
