# AR demo interior models — candidates, licences, previews

Downloaded and tested 18 Dec 2026. Every file is a single-file `.glb` (glTF 2.0 binary) with textures
embedded. Each was validated by parsing the GLB container, then loaded and rendered in a real WebGL
browser (headless Chrome), and the two finalists were also loaded in `<model-viewer>`.

## Recommendation

**`tevy-apartment-room-compat.glb`** — a furnished 6 × 4 m modern apartment living room at real-world
scale. 1.76 MB, 17,484 triangles, CC0 (no attribution needed). It is the only candidate that reads as
a property rather than a game asset, and this variant is the one that loads in `<model-viewer>`.
See Candidate 1 for why there are two files.

---

## Candidate 1 — Furnished Apartment Room (RECOMMENDED)

| | |
|---|---|
| Source page | https://tevy.dev/models/apartment-room |
| Direct download | https://tevy.dev/models/apartment-room/v2/lod0.glb |
| Licence | **CC0 1.0 Universal** — public domain dedication. Commercial use allowed, no attribution required |
| Licence statement (source) | Model page: "All assets are CC0 1.0." Site home: "Browser-sized 3D models … CC0 for any use." The file itself carries `asset.copyright = "CC0 1.0, https://tevy.dev"` |
| Required attribution | None. Optional credit: `Furnished Apartment Room — tevy.dev (CC0 1.0)` |
| Polygons | 17,484 triangles, 23,712 vertices, 17 meshes, 3 materials, 3 embedded textures (1024², 1024², 2048²) |
| Dimensions | 6.21 × 3.00 × 4.17 m, metres, +Y up. Floor sits 0.20 m below y=0, so offset +0.20 m when placing in AR |
| Preview | `renders/1-tevy-apartment-room-hero.png`, `renders/1b-tevy-apartment-room-alt.png`, `renders/5-modelviewer-check.png` |

Content: 6 × 4 m living room, 2.6 m ceiling, oak floor, warm white plaster, two windows with blinds
and curtains, grey wool two-seater, oak coffee table, rug, blue bookshelf, potted plant, arc lamp,
pendant light, wall sconce. Door and blinds are separate nodes (`door`, `blind_left`, `blind_right`)
so they can be animated. Open on the front for a cutaway view.

### Two files — pick one

| File | Size | Loads in three.js | Loads in `<model-viewer>` |
|---|---|---|---|
| `tevy-apartment-room.glb` (as published) | 1.46 MB | yes | **no** — `error: loadfailure` |
| `tevy-apartment-room-compat.glb` (re-packed, recommended) | 1.76 MB | yes | yes |

The published file requires `EXT_meshopt_compression`. three.js r166 with `MeshoptDecoder` loads it
fine, but `<model-viewer>` 3.5.0, 4.0.0 and 4.1.0 all fail on it with `error: loadfailure`, in a plain
page with no other libraries. `renders/5-modelviewer-check.png` is the compat file rendered inside
`<model-viewer>` 4.1.0, so that claim is checked, not assumed.

The compat file was produced with `gltf-transform copy` (meshopt decoded, everything else untouched:
same geometry, same 3 materials, same KTX2 textures, still `KHR_texture_basisu`). It renders
identically. Cost is 0.3 MB.

**On the site:** `<model-viewer>` still needs `KTX2Loader`-style Basis support, which it has built in,
so the compat file drops straight in. Set an explicit camera orbit — model-viewer's default orbit
looks down on the ceiling slab from above. What worked: `camera-orbit="14deg 84deg 5.5m"` with
`field-of-view="34deg"`.

### Caveat — provenance

The model and its licence claim come from tevy.dev, a domain registered 2026-10-06 (about ten weeks
old at download). The CC0 dedication is the site's own statement; there is no separate licence page.
For a client-facing site, keep the file, this page URL and the embedded `copyright` field as the
record. If the client's legal review wants a longer track record, Candidate 2 sits on a domain
registered in 2020 with a dedicated CC0 page — at the cost of a stylized look.

## Candidate 2 — Living Room (Cozy Isometric Rooms Kit)

| | |
|---|---|
| Source page | https://grab3d.com/models/furniture/living-room/ |
| Direct download | https://grab3d.com/dl/living-room/living-room.glb (light tier: `living-room-light.glb`, 1.3 MB) |
| Licence | **CC0 1.0 Universal**, dedicated licence page at https://grab3d.com/license/ — "Use it for anything, commercial or not. No attribution, no account, no fees." |
| Required attribution | None. Optional: `Living Room — Grab3D (CC0 1.0)` |
| Size | 2.49 MB |
| Polygons | 47,163 triangles, 4 meshes, 5 materials, 4 embedded JPEG textures (2K) |
| Dimensions | 4.00 × 3.00 × 4.00 m, metres, +Y up, pivot at base (min y = 0) |
| Decoders needed | None — loads in any glTF viewer, including model-viewer |
| Preview | `renders/2-grab3d-living-room.png` |

**Verdict: rejected on style, not on licence.** Pastel, soft-shaded cartoon isometric diorama — coral
sofa, mint walls, toy plants. It does not look like a property being sold. This is the strongest
licence paperwork of the set if that ever outweighs appearance, and the safest file technically
(no extensions at all).

## Candidate 3 — Furnished Living Room

| | |
|---|---|
| Source page | https://mint.gg/free-3d-models/furnished-living-room |
| Direct download | https://mint.gg/free-3d-models/download/furnished-living-room (redirects to cdn.mint.gg) |
| Licence | CC0 1.0 Universal per the source page: "Free under CC0 1.0: no account, no attribution, commercial use allowed." |
| Required attribution | None. Optional: `Furnished Living Room — mint.gg (CC0 1.0)` |
| Size | 1.66 MB |
| Polygons | 19,928 triangles, 1 mesh, 1 material, 3 embedded JPEG textures |
| Dimensions | 1.76 × 1.11 × 1.90 m — **not real-world scale**, centred on the origin (min y ≈ −0.56). Needs ~3.5× scale and a floor offset for AR |
| Preview | `renders/3-mint-furnished-living-room.png` |

**Verdict: rejected on quality.** mint.gg is an AI model generator. In the render the wall panels are
visibly warped and melted, the sofa cushions are inflated blobs, and everything is one merged mesh, so
nothing can be fixed in the file. The "realistic renders" on the page are AI images, not views of the
downloadable geometry — the file looks considerably worse than its listing. Do not show this to a client.

## Also tested — Two-Storey Cutaway Home (Cozy Home Interiors)

| | |
|---|---|
| Source page | https://3dassets.dev/assets/cozy-home-interiors-two-storey-cutaway-home-4a617fd1 |
| Direct download | https://cdn.3dassets.dev/assets/17237/v1/model.glb |
| Licence | CC0 1.0 Universal, per the asset page |
| Size / polys | 385 KB, 8,684 triangles, 61 meshes, 8 materials, no textures (flat material colours) |
| Preview | `renders/4-3dassets-two-storey.png` |

Very light, and it does read as a two-storey home (kitchen, living, bedroom, stairs), but it is
washed-out pastel with no textures — a dollhouse, not a property. Kept only as a lightweight fallback.

---

## Sources checked and ruled out

- **Poly Haven** — 522 models, all CC0, but the library is props and furniture; there is no furnished
  room or building interior.
- **Khronos glTF-Sample-Assets** — the only building interior is Sponza, under a Cryengine Limited
  License Agreement (`Models/Sponza/LICENSE.md`), not CC0 or CC-BY, with an open licensing-dispute
  issue on it (KhronosGroup/glTF-Sample-Assets#172). Also a 40 MB+ palace courtyard, not a villa.
- **Google model-viewer sample assets** — astronaut, horse, etc. No architecture.
- **Quaternius / Poly Pizza** — CC0 and direct-download, but the house-interior packs are low-poly
  game props, not a furnished villa.
- **Sketchfab CC0** — downloads require a signed-in account, so no direct link was usable.

## How the previews were made

Headless Chrome (SwiftShader WebGL) driving three.js r166: GLTFLoader with MeshoptDecoder and
KTX2Loader, RoomEnvironment IBL, one key directional light with soft shadows, ACES tone mapping,
1400 × 1000 at 1.5× pixel ratio, camera framed from each model's bounding box. The model-viewer
checks used `<model-viewer>` 4.1.0 from jsDelivr. Harness kept in `preview-harness/`: `view.html`
(three.js, `?model=x.glb&az=18&el=5&fov=55`) and `mv3.html` (model-viewer, `?f=x.glb&orbit=...`).
