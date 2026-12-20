I’ve been using AI since ChatGPT launched in November 2022, trying out just about every major model and tool along the way.

I’m trying to help make the RSI-Godsend (ASI) happen everyday.

[Explore my portfolio](https://anthonyabelardo.dev)

## Open Source Contributions

### [bsd-further](https://github.com/1337isnot1337/bsd-further) · Shortening The Weak BSD Proof In Lean

December 20, 2026<br>
[**Merged PR #33**](https://github.com/1337isnot1337/bsd-further/pull/33) · [**GitHub Import Check**](https://github.com/1337isnot1337/bsd-further/actions/runs/50593091029)

I fixed build failures in the Lean formalization of the weak form of the Birch and Swinnerton-Dyer conjecture. One simplification replaced a chain of helper lemmas with a direct maximum over a finite set. The merged changes cut **370 lines and two modules** from the proof.

The full Lean build passed, and I verified that `weakBSD` uses only the three permitted axioms. Both Rattle kernels passed six focused checks. The full Rattle run hit a memory limit.

### [Bob](https://github.com/Bndrwe/bob) · NVIDIA RTX Modeling And Rendering

December 19, 2026<br>
[**Merged PR #32**](https://github.com/Bndrwe/bob/pull/32) · [**Watch The Gear Animation**](https://github.com/AntDX316/AntDX316/blob/main/assets/bob/brass-orbit.gif) · [**Build Guide**](https://github.com/Bndrwe/bob/blob/main/tools/optix/README.md)

I built an optional Windows GPU edition of Bob, a 3D engine for AI agents. I started with an OptiX renderer for still images like this one, then added animation and CUDA modeling so the GPU could build the parts it renders.

![A brass gear, a hollow steel pipe tee, and a blue pegboard rendered in Bob with NVIDIA OptiX](assets/bob/rtx-parts.png)

**The pipe tee had to be hollow all the way through.** I wrote CUDA code to find where the inner and outer walls meet so all three openings connect. I also added support for cutting, joining, and intersecting closed meshes with curved surfaces, with checks for gaps and flipped triangles.

Bob evaluates scripts in WSL. The Windows `bob.exe` runs CUDA modeling and OptiX rendering in the same process, reusing one OptiX session across animation frames.

#### RTX 5090 Results

On my RTX 5090, **18 of 21 STL exports finished faster** than in my previous build. Three smaller cuts took longer. For two high-resolution rings, I timed mesh preparation separately from the complete export.

| Two-Ring Test | Median Time (Before → After) | Speedup |
| --- | ---: | ---: |
| Mesh preparation | 470.88 ms → 16.60 ms | **28.36×** |
| Full STL export | 1.799 s → 1.444 s | **1.25×** |

Across 47 test cases, all **10.4 million triangles** matched the previous build in both vertex positions and winding order.

### [OpenKnots Terminal UI](https://github.com/OpenKnots/terminal-ui) · Code Ownership

February 28, 2026<br>
[**Merged PR #44**](https://github.com/OpenKnots/terminal-ui/pull/44)

I added a `CODEOWNERS` file that names a default owner and spells out who reviews documentation and GitHub configuration changes.

### [OpenKnots Terminal UI](https://github.com/OpenKnots/terminal-ui) · Pull Request Template

February 28, 2026<br>
[**Merged PR #40**](https://github.com/OpenKnots/terminal-ui/pull/40)

I added prompts for the problem being solved, before-and-after screenshots, and the exact test commands and results.

## Selected Projects

### All Action Glass

[![All Action Glass homepage with a blue glass facade and metal cladding](assets/projects/all-action-glass.jpg)](https://www.allactionglass.com/)

Explore architectural metal and glass services in New Jersey. [Visit All Action Glass](https://www.allactionglass.com/)

### Signal News

[![Signal News with topic filters and three illustrated headlines in the Discover feed](assets/projects/signal-news.jpg)](https://signal-news-eight.vercel.app/)

Pick a location to read local headlines and check the forecast alongside them. [Open Signal News](https://signal-news-eight.vercel.app/)

### SoundPlayer

I built this open-source desktop music player with **Electron** and later ported it to **Rust and Tauri**.

[**Source Code On GitHub**](https://github.com/AntDX316/SoundPlayer) · [**Electron Version**](https://github.com/AntDX316/SoundPlayer/tree/legacy-electron-export)

[![SoundPlayer playing Electric Tide with a purple audio spectrum and a library organized by folder](assets/projects/soundplayer.png)](https://github.com/AntDX316/SoundPlayer)

Organize your music into folders, watch the live audio spectrum, and pick up where you left off, even offline.

### ColorPaletteCreator

I built this open-source palette editor with [**Python and Streamlit**](https://github.com/AntDX316/ColorPaletteCreator/tree/main/legacy), then rebuilt it for the browser with **HTML, CSS, and JavaScript**.

[**Source Code On GitHub**](https://github.com/AntDX316/ColorPaletteCreator) · [**Try The App**](https://color-palette-creator-phi.vercel.app/)

[![ColorPaletteCreator showing five swatches from terracotta to deep green and their contrast score](assets/projects/color-palette-creator.png)](https://github.com/AntDX316/ColorPaletteCreator)

I used **Rust compiled to WebAssembly** to extract colors from photos right on your device. Build a five-color palette, check text contrast, and export the colors as CSS.
