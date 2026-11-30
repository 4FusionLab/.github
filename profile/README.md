<p align="center"><img src="https://raw.githubusercontent.com/4FusionLab/.github/main/assets/banner.svg" alt="4FusionLab" width="100%"></p>

<h1 align="center">4FusionLab</h1>
<p align="center"><strong>Less repetition. More design.</strong><br>A community store and independent tools for Autodesk Fusion (Fusion 360), built to make add-ins easier to find, manage, and use.</p>

<p align="center"><a href="#community-store">Community Store</a> · <a href="#4fusionlab-add-ins">Our add-ins</a> · <a href="#in-development">In development</a> · <a href="#filament-color-catalog">Filament catalog</a> · <a href="#for-developers">For developers</a> · <a href="README.ru.md">Русский</a></p>

---

## Community Store

**Our flagship product: a community add-in store for Autodesk Fusion.** Discover add-ins from GitHub publishers, install stable releases, choose versions, and manage installed add-ins and startup in one Fusion palette. Publishers can make their own add-ins discoverable by connecting their GitHub user or organization.

[![Community Store latest release](https://img.shields.io/github/v/release/4FusionLab/CommunityStore?label=release)](https://github.com/4FusionLab/CommunityStore/releases/latest)

**[Explore Community Store](https://4fusionlab.github.io/CommunityStore/)** · **[Download](https://github.com/4FusionLab/CommunityStore/releases/latest)** · **[Publisher guide](https://github.com/4FusionLab/CommunityStore/blob/main/docs/PUBLISHER_GUIDE.md)** · **[Report an issue](https://github.com/4FusionLab/CommunityStore/issues)**

The manifest declares macOS and Windows support. The project documents a macOS Fusion check for version 1.0.0; native Windows Fusion validation remains open. See the [installation and platform details](https://github.com/4FusionLab/CommunityStore#installation).

## 4FusionLab add-ins

Our own add-ins are separate projects. Find their published releases in their repositories; Community Store can also discover eligible GitHub releases.

| Project | What it does | Status | Get it |
| --- | --- | --- | --- |
| **[ExporTo](https://github.com/4FusionLab/ExporTo)** | Export models and sketches to files or open them in installed applications from Fusion. | Stable | [![ExporTo latest release](https://img.shields.io/github/v/release/4FusionLab/ExporTo?label=release)](https://github.com/4FusionLab/ExporTo/releases/latest) |
| **[Paramood](https://github.com/4FusionLab/Paramood)** — Keeper of Measure | Manage user and model parameters, calculate formulas with IntelliSense, and switch between saved model variants in one palette. | Stable | [![Paramood latest release](https://img.shields.io/github/v/release/4FusionLab/Paramood?label=release)](https://github.com/4FusionLab/Paramood/releases/latest) |
| **[Perfora](https://github.com/4FusionLab/Perfora)** — Goddess of holes | Build parametric perforation patterns, ventilation grilles, and organic or Voronoi panels. | Stable | [![Perfora latest release](https://img.shields.io/github/v/release/4FusionLab/Perfora?label=release)](https://github.com/4FusionLab/Perfora/releases/latest) |
| **[Selectra](https://github.com/4FusionLab/Selectra)** — Goddess of choice | Select similar faces and edges, or trace closed contours, without repetitive clicks. | Stable | [![Selectra latest release](https://img.shields.io/github/v/release/4FusionLab/Selectra?label=release)](https://github.com/4FusionLab/Selectra/releases/latest) |
| **[Ejix](https://github.com/4FusionLab/Ejix)** — Spirit of extraction | Extract solid volumes from profiles or planar faces into separate bodies or components. | Stable | [![Ejix latest release](https://img.shields.io/github/v/release/4FusionLab/Ejix?label=release)](https://github.com/4FusionLab/Ejix/releases/latest) |
| **[RuEn](https://github.com/4FusionLab/RuEn)** — Hero of translation | Use assigned Fusion shortcuts while typing with a Russian keyboard layout on macOS or Windows. | Stable | [![RuEn latest release](https://img.shields.io/github/v/release/4FusionLab/RuEn?label=release)](https://github.com/4FusionLab/RuEn/releases/latest) |

### Made with Perfora

<p align="center">
<img src="https://raw.githubusercontent.com/4FusionLab/Perfora/main/docs/assets/examples/honeycomb-panel.jpg" alt="Honeycomb ventilation grille made with Perfora" width="48%">
<img src="https://raw.githubusercontent.com/4FusionLab/Perfora/main/docs/assets/examples/voronoi-panel.jpg" alt="Voronoi perforated panel made with Perfora" width="48%">
</p>

<p align="center"><sub>See more examples and installation instructions in <a href="https://github.com/4FusionLab/Perfora">Perfora</a>.</sub></p>

## Dimensions in the model

### [Mesora](https://github.com/4FusionLab/Mesora) — informational dimensions in the model

[![Mesora latest release](https://img.shields.io/github/v/release/4FusionLab/Mesora?label=release)](https://github.com/4FusionLab/Mesora/releases/latest)

Display informational 3D dimensions for supported distances, angles, lengths, radii, diameters, areas, and perimeters. Measurement definitions, geometry references, offsets and visibility settings are saved with the design and restored when the document opens or Mesora starts. Values are recalculated after model changes; measurements do not create driving constraints.

**Saving clears the displayed graphics, not the saved definitions.** Open Mesora or use **Refresh Dimensions** to show them again. Without Mesora running, the model remains editable and its Mesora dimensions are not displayed.

Native macOS acceptance covers measurement types, selection, visibility, Undo/Redo, model updates, saving and reopening, Drawing transition and restart. **Windows Fusion has not been natively tested.** A completed production drawing and every cloud-save failure/recovery path remain outside the accepted scope. See [Mesora](https://github.com/4FusionLab/Mesora) for details and validation evidence.

## In development

### [Threader](https://github.com/4FusionLab/Threader) — thread modeling (project scaffold)

A new repository for a future Fusion thread-creation add-in. It currently contains the uninitialized shared add-in template, **not a working thread generator**.

**Status: Initial scaffold.** No functional add-in or downloadable release yet.

### [Planara](https://github.com/4FusionLab/Planara) — Goddess of flat worlds

An experimental Fusion surface-flattening add-in intended to unfold selected faces of solid bodies into flat layouts for prototyping and fabrication.

**Status: Early development.** No downloadable release yet.

### [Filamentra](https://github.com/4FusionLab/Filamentra) — Goddess of filaments

A planned Fusion add-in for finding real 3D-printing filament colors by brand, product line, and shade, then installing visual appearances into the active design.

**Status: Planned / pre-development.** Release artifacts exist in the repository, but its documentation does not yet establish a working Fusion implementation. The capabilities above remain planned.

## Filament color catalog

**[Filamentra DataSource](https://github.com/4FusionLab/Filamentra-DataSource)** is the separate, source-backed catalog behind the planned Filamentra add-in. It collects filament manufacturers, product lines, colors, finishes, and provenance.

**[Explore the interactive catalog demo](https://4fusionlab.github.io/Filamentra-DataSource/)** · **[View the catalog data](https://github.com/4FusionLab/Filamentra-DataSource)**

The browser demo previews catalog data; Filamentra documentation does not yet establish a working Fusion add-in. Filament color and finish representations are approximate, not certified engineering material properties.

## For developers

**[Fusion Add-in Template](https://github.com/4FusionLab/.fusion-addin-template)** provides a reusable starting point for new Autodesk Fusion add-ins: a manifest, command starter, offline tests, cross-platform CI, deterministic release archives, bilingual documentation, and `AGENTS.md` guidance. The template must be initialized before it can be used as a product.

**[Shared 4FusionLab platform](https://github.com/4FusionLab/.github)** contains reusable build/release automation and [product README guidelines](https://github.com/4FusionLab/.github/blob/main/README_GUIDELINES.md). These repositories are development infrastructure, not installable add-ins.

## Why 4FusionLab?

We build focused tools to help makers and engineers spend more time designing and less time repeating commands. Every add-in has a distinct personality from the original **4FusionLab mythology**, alongside its documentation, compatibility details, and a place for feedback.

Have an idea, question, or bug report? Find the right project in our [repositories](https://github.com/orgs/4FusionLab/repositories) and open an issue.

---

<sub>4FusionLab creates independent projects and is not affiliated with or endorsed by Autodesk. Licenses, platform support, and limitations are documented in each repository.</sub>
