# LabArt

Black-pen illustrations, animated pixel art, deadpan watercolor illustrations, graphic identities, radiographic images, and experimental Chinese-ink studies. Explore each plugin below.

## Antibes Holiday

Draw relaxed black-pen illustrations, narrative scenes, and expressive marks from a concept or reference.

<table>
  <tr>
    <td width="50%"><a href="docs/antibes-holiday/README.md"><img src="plugins/antibes-holiday/assets/examples/waiter-and-tray.jpg" alt="A waiter balancing a tilted tray and airborne cups"></a></td>
    <td width="50%"><a href="docs/antibes-holiday/README.md"><img src="plugins/antibes-holiday/assets/examples/oversized-sofa.jpg" alt="Two movers carrying an oversized sofa"></a></td>
  </tr>
</table>

[Explore Antibes Holiday →](docs/antibes-holiday/README.md)

## Tephra

Redraw images as moving pixel particles or dithered solids with fracture streaks. Export stills and looping animations.

<table>
  <tr>
    <td width="50%"><a href="docs/tephra/README.md"><img src="plugins/tephra/assets/examples/cave-giant.jpg" alt="A golden particle giant in a cave"></a></td>
    <td width="50%"><a href="docs/tephra/README.md"><img src="plugins/tephra/assets/examples/wave-and-raft.jpg" alt="A breaking wave rendered in white particle strokes"></a></td>
  </tr>
</table>

[Explore Tephra →](docs/tephra/README.md)

## Deadpan Doodles · 沙冰

Translucent pen and watercolor, offbeat proportions, and a straight face.
Draw portraits, animals, plants, objects, and quietly absurd little scenes.

<table>
  <tr>
    <td width="33%"><a href="docs/deadpan-doodles/README.md"><img src="plugins/deadpan-doodles/skills/deadpan-doodles/assets/style/high-forehead.png" alt="Long-haired watercolor portrait with round glasses"></a></td>
    <td width="33%"><a href="docs/deadpan-doodles/README.md"><img src="plugins/deadpan-doodles/assets/examples/portrait-short-hair.png" alt="Short-haired watercolor portrait with stubble"></a></td>
    <td width="33%"><a href="docs/deadpan-doodles/README.md"><img src="plugins/deadpan-doodles/assets/examples/portrait-blond.png" alt="Blond-haired watercolor portrait with a red tie"></a></td>
  </tr>
</table>

[Explore Deadpan Doodles →](docs/deadpan-doodles/README.md) · [中文介绍](docs/deadpan-doodles/README.zh-CN.md)

## Lab Graphic Design · Lab 平面设计

Quiet, exact, material graphic identities. Letters grow from one detail of the
subject, and every element has a reason.

<table>
  <tr>
    <td width="50%"><a href="docs/lab-graphic-design/README.md"><img src="plugins/lab-graphic-design/assets/examples/sun-prints.jpg" alt="Exhibition identity for Anna Atkins: Sun Prints in translucent strip letters"></a></td>
    <td width="50%"><a href="docs/lab-graphic-design/README.md"><img src="plugins/lab-graphic-design/assets/examples/shenguang-enamel.jpg" alt="Identity for a Shanghai enamelware workshop with a hanging point on 申"></a></td>
  </tr>
</table>

[Explore Lab Graphic Design →](docs/lab-graphic-design/README.md) · [中文介绍](docs/lab-graphic-design/README.zh-CN.md)

## X-ray

Radiographic images with layered density, coherent transmission, and visible
internal structure. Explore objects, textiles, and living gestures.

<table>
  <tr>
    <td width="50%"><a href="docs/x-ray/README.md"><img src="plugins/x-ray/assets/examples/hand-and-ball.png" alt="Hand and ball"></a></td>
    <td width="50%"><a href="docs/x-ray/README.md"><img src="plugins/x-ray/assets/examples/player-and-keys.png" alt="Player and keys"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="docs/x-ray/README.md"><img src="plugins/x-ray/skills/x-ray/assets/style/folded-shirt.png" alt="Folded shirt"></a></td>
    <td width="50%"><a href="docs/x-ray/README.md"><img src="plugins/x-ray/assets/examples/handbag-front.png" alt="Handbag, front view"></a></td>
  </tr>
</table>

[Explore X-ray →](docs/x-ray/README.md) · [中文介绍](docs/x-ray/README.zh-CN.md)

## Jie Mo · 解墨 — Experimental

Explore connected black-ink strokes, wet transitions, and rich focal detail.
Candidate `0.2.0-rc.1` includes a 14-image study with visible limits: camera passages
partially meet the criteria, while anatomy and cosmic forms still need work.

<table>
  <tr>
    <td width="38%"><a href="docs/deconstructive-ink/README.md"><img src="plugins/deconstructive-ink/assets/examples/camera-candidate.png" alt="Partially successful folding-camera ink test"></a></td>
    <td width="62%"><a href="docs/deconstructive-ink/REPORT.md"><img src="plugins/deconstructive-ink/assets/examples/test-overview.jpg" alt="Fourteen experimental ink images, including unresolved results"></a></td>
  </tr>
</table>

[Explore Jie Mo →](docs/deconstructive-ink/README.md) · [中文介绍](docs/deconstructive-ink/README.zh-CN.md) · [Study record](docs/deconstructive-ink/REPORT.md)

## Marketplace

```text
codex plugin marketplace add haorantang97/LabArt --ref main
```

Each marketplace source points to `plugins/<name>/`. For standalone Skill installation,
select only `plugins/<name>/skills/<name>/`; this directory contains its runtime
instructions, resources, UI metadata, and license. Plugin-level screenshots are
used by the marketplace interface. Repository introductions, design records, and
development tests live outside the plugin packages.

After a new release, refresh the marketplace and install the desired plugin version:

```sh
codex plugin marketplace upgrade labart
codex plugin add deadpan-doodles@labart
```

Replace `deadpan-doodles` with the plugin you use. Check the reported version and
start a new task to load it. A marketplace refresh alone does not establish that
an already installed plugin was updated.

[Package checks](docs/VALIDATION.md) · [Changelog](CHANGELOG.md) · [License](LICENSE)
