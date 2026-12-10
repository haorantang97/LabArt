<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/deconstructive-ink/hero-dark.svg">
  <img src="../../assets/deconstructive-ink/hero-light.svg" alt="Jie Mo · 解墨 — connected ink, rich focal detail" width="100%">
</picture>

# Jie Mo · 解墨

[← LabArt](../../README.md) · [中文](README.zh-CN.md)

**Experimental candidate · 0.2.0-rc.1**

Translate recognizable subjects into monochrome Chinese-ink images with connected brush movement, interpenetrating washes, detailed focal areas, and quiet paper reserve. This Skill guides an image-capable agent; it does not contain a model or an ink simulation engine.

## Try it

Install the standalone Skill with GitHub CLI:

~~~sh
gh skill install haorantang97/LabArt plugins/deconstructive-ink/skills/deconstructive-ink@main --agent codex
~~~

Or install the Codex plugin:

~~~sh
codex plugin marketplace add haorantang97/LabArt --ref main
codex plugin add deconstructive-ink@labart
~~~

If LabArt is already added, run `codex plugin marketplace upgrade labart` before adding the plugin. Start a new task to load an installed Skill. Actual image creation requires the host's image-generation tool. The package has no separate API-key requirement.

## A concrete request

~~~text
Use $deconstructive-ink to paint a folding bellows camera in a portrait frame,
seen from an oblique three-quarter view. Keep the lens and bellows recognizable.
Concentrate detail at connections; let secondary body edges merge into pale ink.
After generation, inspect stroke continuity, wet transitions, and detail contrast.
~~~

The agent preserves the subject, view, framing and scope, writes a short prompt, generates the requested number of images, then checks the whole composition, connected stroke groups and close details. The camera below is a **partially successful test**, with softer transitions around the body and base but still overly complete mechanical boundaries.

<img src="../../plugins/deconstructive-ink/assets/examples/camera-candidate.png" alt="Experimental folding-camera ink image" width="440">

## Visual criteria

- Follow a stroke through changes in pressure, direction, width and ink load.
- Let adjacent ink layers meet, while keeping selected clear edges and paper gaps.
- Concentrate small and medium marks at important contacts and turns.
- Give quieter regions less detail; avoid equal sharpness or softness everywhere.
- Use paper reserve inside the subject as well as around it.

## What the study found

The 2026-09-20 study contains 12 text-only images and two technique-reference explorations. The publication on 2026-12-10 preserves those outputs; it is not a new generation test.

| Subject | Observation |
|---|---|
| Folding camera | Some connected ink and focal detail; structure remains too neatly enclosed. |
| Shoulder and arm | Muscle fibers remain overly uniform; scope and cropping drift. |
| Planetary impact | Motion is readable, but closed spheres and separate blotches remain. |

These are qualitative agent assessments, not general style validation. Anatomy accuracy was not assessed. The generator's seed and exact model version were not exposed, so the wording changes cannot be credited with causal improvements.

[All 14 images and observations](REPORT.md) · [Contact sheet](contact-sheet.jpg) · [Exact prompts and hashes](manifest.json) · [Portable HTML gallery](gallery.html)

<img src="contact-sheet.jpg" alt="All fourteen experimental images, grouped by subject and test round" width="100%">

## Package and updates

The standalone installation unit is `plugins/deconstructive-ink/skills/deconstructive-ink/`: instructions, UI metadata, four reference documents, two used calibration images, version and license. Repository documentation and the 14-image study stay outside the plugin package. Three unused legacy calibration files are omitted; the candidate's instructions, recipes and two used calibration PNGs are preserved.

To update a standalone copy installed by the command above, repeat that command with `--force` after preserving any local edits. For a plugin update, refresh the marketplace and add the plugin again; check the reported version. Publishing and file installation do not establish host activation or visual quality.

## FAQ

**Does it simulate real ink?** No. It is an image-generation and review workflow. Earlier directional postprocessing experiments are not bundled into the default flow.

**Is a reference image always required?** No. Text-only generation is the default. Calibration images have a limited technique role and are checked for subject or composition drift.

**Why a candidate?** The current tests still show regular fibers, enclosed forms and patchy ink. The package makes these limits visible instead of claiming a stable style.

## Contributing and license

For a rule change, include the exact prompt, unmodified outputs, a localized description of the visual problem, and a comparison that preserves the subject. Keep structural checks separate from aesthetic judgments.

[Package validation](VALIDATION.md) · [Skill instructions](../../plugins/deconstructive-ink/skills/deconstructive-ink/SKILL.md) · [PolyForm Noncommercial 1.0.0](../../plugins/deconstructive-ink/LICENSE)
