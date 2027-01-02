## 0.4.74 (newest)
- Vegetation distance culling is back: grass, plant and tree batches over 16 instances are split into
  60 m cells (node at the cell centre, instances relative, visibility range 70 m + 15 m fade), with the
  group keys and the cell keys both sorted so the pass runs in a fixed order.
- Why it can ship now: the geometry set is provably identical between runs - the order-independent
  position sum and xor match exactly (776,969,750 / 1,778,048,489,574) across runs. Only which
  instance sits in which batch moves, and that changes node counts, not pixels.
- Step B, car paint: dielectric clear coat, metallic 0.12 / roughness 0.20 / specular 0.72 / rim 0.22.
- Step B, bike paint: same recipe (metallic 0.12 / roughness 0.20 / specular 0.72 / rim 0.20), and the
  garage repaint no longer resets the finish to different values than the build used.
- Whole frame: 783 -> 655 draw calls (-16%), 1,367,753 -> 750,747 primitives (-45%).
- Where the remaining frame-to-frame difference lives: sky band 28.8%, mid band 12%, road 0.13%,
  controls 0.02%. The geometry is stable; the sky/cloud layer is not. That is the open item.
- versionCode 96, armeabi-v7a only, 35,520,898 B, sha256 018c0c45d1464d4e8bdcc52293975f3629cc6bde5dc521a31583ebd4cae8c53f
- gdc: instance_batcher 6,750 5c3debb3..., traffic_vehicle 13,626 67ae4d0a..., bike_model 34,926
  eef99c91..., world_builder 147,822 9fe4d9e5...

## 0.4.73
- Prop batching kept and made reproducible: batches are keyed on the mesh plus a material signature
  (texture content hash, colour, metallic, roughness, emission) instead of object identity, because
  instance ids are reused and made the batch count differ between runs. Props 429 -> 235 draw calls;
  whole frame 783 -> 731.
- World determinism: after the key change the world builds with the same node counts every run
  (MultiMesh 314, MeshInstance 120, PropBatch 213, identical across runs).
- REVERTED: vegetation distance culling. It worked (783 -> 667 draw calls, 1,320,507 -> 759,661
  primitives) but it made the node count vary between runs (1621 vs 1664), so the build stopped being
  reproducible. A deterministic split has to come first; a reproducible world is worth more than the
  saving.
- Still not pixel-reproducible: two runs of identical code differ by 12-15% of the frame even with the
  clock frozen, so the remaining variance is inside the build (positions, not counts) and is the next
  thing to isolate before any look-sensitive work.
- versionCode 95, armeabi-v7a only, 35,517,509 B, sha256 8d347fed23b5020c47ec0d98a4854e764031db9e53bea78161dbcd6b17926417
- gdc: instance_batcher 6,561 7b4aed6a..., world_builder 147,822 9fe4d9e5..., world 14,213 2efede52...

## 0.4.72
- STEP A of the graphics plan, part 1: props batching. Static props used to make one batch per
  (mesh + material object), and the kit builds a fresh material per instance, so the map carried 429
  prop draw calls for 1,003 objects. Batches are now keyed on the mesh plus a material signature
  (texture, colour, metallic, roughness, emission), so identical-looking props share one batch.
  Props category: 429 -> 235 draw calls.
- STEP A part 2: vegetation distance culling. Grass, plants and trees are 41% of the world's
  triangles and a clump is a couple of pixels past 60 m. Their batches are split into 60 m cells,
  each with its own visibility range (70 m + 15 m fade), so far cells stop being drawn. Geometry is
  untouched - only what is off screen is skipped.
- Whole frame: 783 -> 667 draw calls (-15%), 1,320,507 -> 759,661 primitives (-42%).
- versionCode 94, armeabi-v7a only, 35,511,679 B, sha256 33cc28ab86a6daf1453605d3b60b88d3df963f89703eb6a811804e9e71caa279
- gdc: world_builder 147,822 9fe4d9e5..., instance_batcher 5,475 ed3f1c21..., world 14,213
  2efede52... (traffic_vehicle unchanged at 13,374 77c7fee4... - not touched this round)
- KNOWN LIMIT: the world frame is not reproducible. Two renders of IDENTICAL code differ by 15.7%
  of the frame (city layout, props and clouds are randomised), so a pixel A/B of a world frame cannot
  prove "no visual change" until the world build itself is seeded. The props change is verified by
  construction (same mesh, same material object, same transforms; only the grouping changed).

## 0.4.71
- Traffic geometry cut: the car's shading grid was far too dense for a vehicle seen at 8 m. One car
  went from 28,392 to 10,632 vertices (bumpers 3,552 -> 480, body 22,272 -> 7,584); the silhouette,
  the chamfer edge and the round arches are untouched, only the interior grid is lighter.
- Whole-world cost: 1,413,937 -> 1,320,507 primitives per frame (-6.6%, 93,430 triangles).
  Draw calls stay at 783-788: fewer vertices does not change them, traffic is 96 of those calls.
- Look check at 8 m and at every other angle: pixel diff 0.09-0.36% of the frame, no banding, no
  broken edges.
- versionCode 93, armeabi-v7a only, 35,499,497 B, sha256 e9a5107ec7b1722723a512d86478885f43cd831ed671da07f7fe658f70f96aa7
- gdc: traffic_vehicle 13,374 77c7fee4... (0.4.70 had 13,368 9e745cd6...), traffic_manager unchanged
  at 11,431 44cdc693... - that file was not touched this round.

## 0.4.70
- FIXED: traffic cars changed colour every time they were recycled, and every recycle stacked 7 more
  MeshInstance3D on the car and never removed the old ones. setup() now rebuilds the meshes only when
  the kind changes; a car keeps its paint for its whole life. Measured: 20 recycles -> same paint,
  mesh count unchanged (7 for a car, 5 for truck/bus/auto/bike); live world 273 meshes at t=0 and 273
  after 180 s of riding (was growing without limit).
- Palette widened: car 6 -> 14 colours, truck/bus 3 -> 6, auto/bike 2 -> 4, and the manager hands each
  vehicle a colour nobody else on the road is wearing. Pedestrians get 8 paints instead of one.
- FIXED: traffic lights never changed. InstanceBatcher.flush() batches and frees every unnamed mesh
  under the world root, and the two lamp meshes were being swept up (their dict refs came back freed:
  6 errors in a 60 s sim, and both lamps stayed lit). Lamps now have unique names, stay live, and the
  phase really switches: two states seen, red/green alternating, 0 invalid refs.
- versionCode 92, armeabi-v7a only, 35,492,364 B, sha256 04863e4e15860a3865676f8cfec4db81b46ad8aaf24770d67b40c3c6cbade580
- gdc: traffic_vehicle 13,368 9e745cd6..., traffic_manager 11,431 44cdc693..., world_builder 145,720
  68784409... (mesh_builder unchanged at 13,486 db432f19... - that file was not touched)

## 0.4.69
- Car profile, final geometry round: windscreen raked back (roof's front edge 25 cm behind the cabin base) and rear glass leaning 7 cm forward; both glass panes sit on the raked faces, and the side panes were re-cut so they stay inside the new A- and C-pillars.
- Shoulder crease: a 1.5 cm ridge along the beltline down both flanks.
- Bumpers now a fixed charcoal (#34373d) instead of a darkened random body colour, so every car's bumpers read the same.
- Cumulative silhouette change vs 0.4.68: side 10.5%, 3/4 8.6%, rear 7.2%.
- versionCode 91, armeabi-v7a only, 35,486,036 B, sha256 8bfc73b46f56bf27378064ed50d71f5935b313f12e54fa64fc676a56c132d4c8, signed v2 + v3 with the same debug key.
- gdc inside the APK: mesh_builder 13,486 B db432f19..., traffic_vehicle 12,489 B e285b37c... (0.4.68 had 10,542 / 11,497), so the new code is really in the build.

## 0.4.68
- Traffic car: 15 cm chamfer on the body's vertical corners (12 cm on the cabin), vertex-colour edge shading (faces darken into their edges instead of one flat tone), and the rear panel no longer shares a plane with the body's rear face - that coplanarity was fighting across the whole back of the car.
- Taillights 3 cm proud of the rear panel; boot/bonnet start 2 cm inside the body; boot deck and the lower rear segment stop short of the rear panel so no two boxes overlap face-to-face.
- versionCode 90, armeabi-v7a only, 35,481,923 B, signed v2 + v3 with the same debug key as 0.4.64.
- Still boxy: the roof is as wide as the beltline and the wheels still hang under the body. Next: roof taper, real wheel arches, rear bumper, tailgate seam, roof rails.
- 66 tests pass. Not tested on a phone.

## 0.4.67
- Same game code as 0.4.66: MeshBuilder.box() winding fixed (every box was drawn inside-out), car cabin clean, taillights back, rear panel step gone.
- Built with the gradle pipeline: v1 + v2 signing (META-INF/CERT.SF + CERT.RSA), armeabi-v7a only, versionCode 89, 35,448,347 B, signed v2 + v3 (same profile as 0.4.64).
- vs 0.4.64/0.4.65 packaging: single classes.dex instead of 13 (AGP 8 native multidex), engine .so 67,388,228 B instead of 73,542,396 (the template's lib is already stripped; 0.4.64 shipped it unstripped - same 4.8.stable.official engine either way).
- 66 tests pass. Not tested on a phone.

## 0.4.66
- Every box in the game was drawn inside-out: MeshBuilder.box() wound all six faces anticlockwise, so Godot culled the outside and showed the inner surface with a flipped normal. Fixed once in box() (quad_out); proved with a one-box six-face test scene before and after.
- What the player saw because of it: a big light grey panel on the traffic car's cabin, and small boxes (taillights) showing through the body. Both gone; the car's back reads as a closed boot with two red lights and a centred rear window.
- Taillights now sit 3 cm proud of the rear panel; rear panel is full width plus 1 mm a side (the 1 cm step on the body edge is gone).
- 66 tests pass. armeabi-v7a only, 35,385,039 B, versionCode 88, signed with the same debug key as 0.4.64/0.4.65.
- Gradle build (assembleStandardRelease). vs 0.4.65: single classes.dex instead of 13, v2 signature only (no v1 META-INF), engine .so stripped (67,388,228 vs 73,542,396 B). Same game content: mesh_builder.gdc 7,124 B md5 efcfc28b... (0.4.65: 6,981 B 533b7e58...), traffic_vehicle.gdc 10,826 B md5 1c001ef5... (0.4.65: 9,333 B ef1be500...).

## 0.4.65
- Traffic car body rebuilt: three-box shape (bonnet, cabin, boot) instead of one slab with a box on top.
- Cabin has two side panes per side with a body-colour pillar, separate windscreen and rear glass, and the roof is the cabin's own top (no plate hanging over the windscreen).
- Real wheel arches: the lower body is built in three pieces, so each wheel sits in an opening with a dark cavity behind it, one wheel per axle from the side.
- Boot closed: rear panel runs from the sill to the lid, boot lid seam added, rear window added.
- Wheels have a hubcap disc (no more black donut), headlights sit in the nose face, taillights on the tail face, door seams and mirrors added.
- 66 tests pass. armeabi-v7a only.

## 0.4.64 (newest)

- versionCode 86, armeabi-v7a only, 38,583,167 B, sha256 19a851c796bfc5515bf6287b6ebf8bb8fe7c4aa19cc2dd62ea50f6352c41301b
- world_builder.gdc 146,188 B md5 480ec924484c2108378c7c3fdf73c2e3; bike_model.gdc 34,729 B md5 fd5751755e23b270027f5e9a7faa0233
- 66 tests pass (godot --headless scenes/tests.tscn)
- HUD: safe-area layout. Every button placed from the screen's usable rect and from its neighbour's size, 40 px clear of the edges (was 12). Fixed the overlaps the phone recording showed: GAS over pause (3 px), N2O over RST on 19-20:9 screens. Money label has its own top-right corner, the button column starts below it. Objective pill no longer reserves a second line when there is no timer.
- Rider: the glb's baked T-pose mannequin is hidden and both bike paths now build one posed rider (torso with waist/chest taper, helmet with chin bar + visor + spoiler, hands on the grips, knees out past the tank, boots on the pegs).
- Ground: the block-wide grey pavement slab with a joint grid is gone; pavement is now 4.6 m strips along the block edge with the joints only inside the strips and a separate kerb.
- Clouds: isotropic texture, two crossed quads per cloud, moved out to 620-1450 m and 180-300 m high.
- Not tested on a phone. All numbers are from the llvmpipe desktop render.

## 0.4.63 (newest)
- versionCode 85, armeabi-v7a only, 38,557,849 B
- sha256 eedf46ad58067506bafa1204a9ae3926508d379669dfc82f1ddd16a04e50ac8a
- world_builder.gdc 139,604 B md5 336bac9af30f6f1b518fb724b5ba38d8
- bus/truck side: 6 real windows per side with pillars, windscreen, rear window, kerb door; truck cargo ribs
- village: 21 crop plots (soil + meds + crop rows) on 3 rings, mud walls, 14 cattle
- clouds: 20 noise-textured quads, unshaded, 60-130 m up
- 42 automated tests pass
- not sent to the user

## 0.4.62 (newest)

- Ghat / pahad ab asli rang dikhata hai. Do bug the: (1) terrain ke saare triangle ke normals NEECHE ki taraf the, isliye pahad suraj ki roshni hi nahi le raha tha - sirf ambient, isliye rang ka koi asar nahi dikhta tha aur slope flat grey lagta tha. Winding theek ki, normals upar, smooth normals. (2) fog density 0.0014 ghat ko 35-75% dhul deti thi; ab 0.0004 (High) - poore world me fog kam kiya (Low 0.0026->0.0008, Med 0.0019->0.0006, High 0.0014->0.0004, Ultra 0.0011->0.0003).
- Horn ka functional test add hua (player trigger hota hai). Tests: 42 passed, 0 failed.
- Lake is build me NAHI hai (kinara hard cut, paani flat) - agle build me.
- versionCode 84, armeabi-v7a.

## 0.4.61 (newest)
- Static prop batching: 999 prop part meshes merged into 371 MultiMeshes (keyed by source mesh path, skipping anything under a scripted node so traffic and the bike keep their own nodes). MeshInstance3D 1284 -> 285, nodes 7108 -> 6496, draw calls 638 -> 519.
- APK 38,545,561 B, armeabi-v7a only, versionCode 83.

## 0.4.60 (newest)
- Load/RAM pass, first step: the ghat road carried 2060 grass clumps (grass_large is 149 triangles each, 306k triangles of decoration). Now one clump per side. Nodes 9176 -> 7104, static memory 122.9 -> 114.6 MB, world build 1439 -> 1370 ms.
- Measured baseline for the next steps: 1284 meshes, 492 unique materials, 7 textures (20.7 MB texture memory), 617-662 draw calls and about 1.16M primitives per frame, 158 Label3D, 9 lights.
- APK 38,541,465 B, armeabi-v7a only, versionCode 82.

## 0.4.59 (newest)
- Hoarding night contrast: the backlit face is now the brand colour lightened 8% (was 30%) and the name is warm cream, so the board stays lit without washing out. Text vs panel contrast 1.59 -> 2.24, panel still 2.09x brighter than the wall behind.
- APK 38,537,369 B, armeabi-v7a only, versionCode 81.

## 0.4.58 (newest)
- Hoarding text: every name is measured against its own rendered width and fitted so at least 8% of the panel stays empty on each side (widest name RATHORE STEEL = 5.50 m of the 5.88 m allowed). Centred on the panel, not on the block.
- Brand block now reads: light neutral panel body with a proud, centred brand colour block on top.
- Night: panel is its own light source. Panel patch 157.4 vs the wall behind 46.7; only 4.2% of the frame is brighter (lamp bulbs and lit windows).
- APK 38,537,369 B, armeabi-v7a only, versionCode 80.

## 0.4.57 (newest)
- Hoardings rebuilt to the parent's three notes: 3 m legs with the panel bottom at 3 m (eye height), a brand colour block with the name filling about 65% of the panel width plus a tagline under it, and a real backlit face (own emissive quad) with a soft warm spill on the wall behind.
- APK 38,537,369 B, armeabi-v7a only, versionCode 79.

## 0.4.56 (newest)
- Night lamp pool decals switched on: soft radial fade, warm (1.0, 0.72, 0.42), additive, no hard edge. Same frame with and without: point under the lamp 1.365 -> 2.158 while the frame average stayed 61.18 -> 61.54, so the same light is redistributed into pools instead of washing the road.
- Lamp energy 9.75 -> 8.0 because the decal now carries the pool.
- APK 38,533,273 B, armeabi-v7a only, versionCode 78.

## 0.4.55 (newest)
- Night street lamps: colour warmed to (1.0, 0.72, 0.42) and energy 6.5 -> 9.75. Measured on the same frame: warmth (r-b) under the lamp 0.161 -> 0.293, 10.9 m away 0.042 -> 0.125, frame mean 45.76 -> 48.02.
- APK 38,533,273 B, armeabi-v7a only, versionCode 77.

## 0.4.54 (newest)
- City hoardings: 36 kerb-side billboards (9 x 4.4 m panel, 7 m legs) with big readable names, backlit at night.
- Kept from 0.4.53: shop board glow (3x2 vertex-colour gradient), awning overlap proven identical.
- APK 38,529,177 B, armeabi-v7a only, versionCode 76.

## 0.4.53 (newest)

versionCode 75 | armv7 only | 38,529,177 bytes | sha256 0cb065643c364b78c0323b6bf401edf6fd9e2cf0b356bb6e73d5c5b34ae62542
world_builder.gdc 121,806 B md5 513250704b332360631a241f11d849b1

- Shop board glow is no longer one flat panel: three columns by two rows of quads with vertex colour give the
  ends a little darker, the middle warmer and the bottom edge dimmer (about 5-7%). Measured on the close camera:
  left edge 222,174,144 vs centre 233,187,158.
- Awning overlap checked: the same close-up with CityAwnings + CityAwningShade hidden is byte-identical on the
  board (232,186,155 both ways), so the board does not render over the awning - they are separate and the awning
  is below it. Only the wall under the board changes when the awning is hidden.

## 0.4.52 (newest)

versionCode 74 | armv7 only | 38,525,081 bytes | sha256 358f6273dc57f88f6e5a22985eef58401edfda6c3f788fb836d684815f3e0e36
world_builder.gdc 121,271 B md5 9c7f1354a8d54dddebf013b394ecfe6b

- SHOP BOARDS FINALLY LIGHT AT NIGHT. Root cause: the backlit quad was emitted at `zf - side * 0.12`, i.e.
  inside the building behind the painted board (the name label sits at `zf + side * 0.12`, which is the
  street face). A magenta probe had found zero magenta pixels anywhere in the frame, which is what pointed
  at the position rather than the material. Quad moved to the street face and made two-sided.
- The glow is tinted with the board's own paint lifted towards white, so the bazaar keeps red/yellow/blue
  boards at night instead of one cream colour.
- Board spill enabled: three nested quads on the wall under the board, street side, with the vertex alpha
  now used as albedo (it was ignored before, which is why the old attempt read as one hard beige block).
- Day render checked: no glow, no spill in daylight (night-only toggles still work).

## 0.4.51 (newest)

versionCode 73 | armv7 only | 38,525,081 bytes | sha256 97e2d48fdb582f60b62c12fb28d0cec1f81dbbfa319aced00a1094328cc58c1f
world_builder.gdc 121,415 B md5 e9e5f005237e925bc3837e53cb7a94a7

- Footpath: the speck layer and the damp patches are GONE. They sat on the noise grid at even spacing and read
  as a pattern, not as dirt. What is left is broad tonal variation plus very light grit; the slab joints carry
  the scale. Tile scale unchanged (1 repeat / 5.5 m) on the owner's instruction.
- Pavement base albedo #a6a6a3 -> #8f8f8a: concrete with dust is darker than fresh asphalt, and the footpath was
  reading brighter than the road.

## 0.4.50 (newest)

versionCode 72 | armv7 only | 38,525,081 bytes | sha256 45fa768ba93ff061675b375642f9027644f93a6c7964fbb967c1982c1da73f55
world_builder.gdc 121,260 B md5 848c06f5cc7556376297fc24cccf38cb

- Footpath texture: the damp patches covered about a third of the concrete at 0.22 strength and read as small
  heaps of dirt at gameplay distance. They are now rare (threshold 0.34 -> 0.58) and half as strong (0.10), and
  the speck/grit layers are softer (0.06/0.07 -> 0.03/0.05). Measured on the same camera: crop_pave_before vs
  crop_pave_after. The effect is subtle; the tile scale itself is unchanged (1 repeat / 5.5 m).

## 0.4.49 (newest)

versionCode 71 | armv7 only | 38,525,081 bytes | sha256 89b38ae8b79f3e2f80545ebc7ffe6643ba67cfa0d062277c11cf39fc68b43373
world_builder.gdc 121,207 B md5 a654b26b23b74e0ea63f681b1b549f87

- The "hard white trapezoid on the road" was NOT the headlight: hiding the bike left it byte-identical and
  switching the spot light off changed nothing there. It is the centre-line lane DASH, lit by the street lamp.
- Road paint is now a dirtier off-white (#e6e6dd -> #c4c4b8) and its emission is off at night, so a dash in
  front of the camera no longer reads as a glowing shape. Night dash pixel 178,168,160 -> 126,117,107;
  day paint still bright (242,255,254). Road brightness unchanged (35,37,46).

## 0.4.48 (newest)

versionCode 70 | armv7 only | 38,525,081 bytes | sha256 3f2f56a598d71107e7fdd7dbbd0f374c068157352f15ee7f5972c84e27dbd55a
world_builder.gdc 121,432 B md5 41f7ca340b98db528eaf3c8db8570459

- Night lighting root cause: the gl_compatibility renderer was forced to VERTEX shading, so per-pixel
  OmniLight pools barely registered and the whole city read black at night. `rendering/shading/overrides/force_vertex_shading=false`.
- Street lamps: one lamp per block left the kerbs 120 m apart, so the nearest lamp to the spawn was 113 m
  away and the street-light pool never had a lamp near the bike. Lamps now stand every ~30 m on both kerbs
  of every block, batched into two meshes (poles + emissive heads), so density costs 2 draw calls.
- Street-light energy 4.2 -> 6.5, range 21 -> 25: the pool on the tarmac is now visible.
- Painted pool discs softened (r 4.6 -> 3.8, alpha 0.20 -> 0.15) now that real lights do the work.

## 0.4.47 (newest)
versionCode 69 - armv7 only - 38,525,081 bytes
sha256 31f7ede978b97ed06ef695ee722b0ec0f75d35d28d4daf158b5fd214ee0e1579
- shadows are shade, not holes: sky fill 0.18 -> 0.26 and shadow opacity 0.82 -> 0.76, so a shadow
  carries the sky's blue instead of going black
- night: ambient 0.11 -> 0.19 (the city was a black hole between lamps)
- shop boards are backlit at night: a thin unshaded quad in front of each painted board, hidden in
  daylight and switched on with the night kit. No extra light in the scene, so the 4-5 light cap is
  untouched.
- no change to vehicles, highway

## 0.4.46 (newest)
versionCode 68 - armv7 only - 38,520,985 bytes
sha256 7c8b164d61b7424d8c7db529c296873838a858864e9311d2ab0c33ff05f533f6
- buildings now CAST SHADOWS without paying for it: each building drops a 12-triangle box that
  renders only into the shadow map (SHADOW_CASTING_SETTING_SHADOWS_ONLY). The batched building
  MultiMesh still does not cast, so the colour pass cost is unchanged. At 16:00 the pavement in
  front of the shops is now in shadow instead of flat lit.
- shutter is dull blue-grey with a top-to-bottom gradient instead of one bright #8d9498 panel
  (sampled 135,161,187 -> 76,97,120)
- awning end caps closed and the valance back face is dark, so the canvas no longer ends in mid air
  with a white sliver in front of it
- the thela's wheels were the black blob: 0.68 m wheels 1.04 m apart, now 0.56 m, tucked under the
  deck, with an axle
- no change to vehicles, highway or night lighting

## 0.4.45 (newest)
versionCode 67 - armv7 only - 38,520,985 bytes
sha256 cbae6c28ca55c5a2f6c198714439ae43a789d93fa654edfd5d2962f88d3e1896
- ROOT CAUSE of the white floor trays: they were painted into the generated facade texture
  (a #efe9dd 4 px sill under all 24 windows of the tile), not modelled. Sills are now concrete
  grey with a 2 px shadow line under them. White pixels in the building columns 46 -> 3.
- shop frame/lintel #efe9db -> #a9a396 (it sampled 255,255,255 above the shutter)
- concrete parapet/cornice/stair head darkened (#cdc6b8 -> #a49d8e, #a29a8b -> #837c6e)
- cornice overhang foot+0.6 -> foot+0.26 so it stops hanging past a block corner as a bright slab
- no change to vehicles, highway or night lighting

## 0.4.44 (newest)
versionCode 66 - armv7 only - 38,520,985 bytes
sha256 5dbf1cb42cc73f8097220d607381a437b9853d854beaa01f176b2f3c9613d3cb
- white "tray" ledges on the buildings: measured, they belong to the building model, not to my
  detail mesh. Covered now by a concrete band at 0.54 of the building height and a parapet that
  starts 0.45 m below the roof line.
- awning underside was still 207,233,238 on the light stripe (canvas colour at 0.62). Underside is
  now one flat dark canvas tone; awning depth 1.8 m -> 1.35 m so it does not hang far over the walk.
- sacks rebuilt as bulging bags with a tied neck instead of boxes.
- no change to vehicles, highway or night lighting

## 0.4.43 (newest)
versionCode 65 - armv7 only - 38,520,985 bytes
sha256 feb91bda52aaf2c2dad0eaa8627cf8306dbca7011d48911bb2a3ec1e8c3cc12b
- building depth from geometry, not texture: roof parapet on all four edges, cornice over the
  shop board, floor bands at every storey, balcony / AC unit / jali per building, rooftop water
  tank, TV antenna and stair head
- shop goods on the footpath against the wall: crates, sacks, LPG cylinders, paint tins, a bundle
  of steel rods leaning on the wall, and a hand cart (thela) with produce
- awning underside darkened so the canopy has real depth instead of a white bedsheet
- no change to vehicles, highway or night lighting

## 0.4.42 (newest)
- versionCode 64, armeabi-v7a, 38,512,793 bytes
- moire fix: building facade textures rebuilt at 256 px instead of 64 px (mipmaps + anisotropic), so the window sills and floor bands stop shimmering into a zigzag at distance; footpath aggregate dots lowered in contrast and count (joints untouched); awning width halved so each awning stays inside its own shop front instead of running together into one canopy; night facades no longer double-draw lit windows

## 0.4.41 (newest)
- versionCode 63, armeabi-v7a, 38,512,793 bytes
- shop pass 4: concrete slab joints on every footpath (geometry, every 1.9 m both ways, reads at 8 m), awnings rebuilt as a real slab with 6 cm front thickness, side faces, striped valance and hanging cloth, stronger two-tone stripes, parked bikes rebuilt with a frame triangle, filled engine block, seat above the tank and a raked fork (one or two per shop, not a kerb full of planks), baked soft shade under each awning on the footpath, shadow bias experiment reverted (no facade acne)

## 0.4.40 (newest)
- versionCode 62, armeabi-v7a, 38,504,212 bytes
- shop pass 3: pavement repeat 5.5 m with per-block random UV offset + mirrored repeat + anisotropic filtering (checkerboard gone, grain crisp), blocking bus shelter moved to the far pavement edge, market stalls off, parked bikes rebuilt with eight-sided wheels and a side-stand lean (no more crates), awning stripes and hem, rolling shutters re-ribbed horizontally so a steel shop never reads as glass, night-light pool capped at 4-5 by quality preset, headless regression runner fixed (40 checks)

## 0.4.39 (newest)
- versionCode 61, armeabi-v7a, 38,495,867 bytes
- shop pass 2: pavement texture tiled every 2 m (no more smear), awning rebuilt as a sloped canvas bolted into the wall with support rods and shadow casting, awning colours faded and only 62% of shops get one, pedestrians moved onto the pavement 1.55 m off the wall, 4 shop types by name (open counter / shutter / glass showroom / small stall)

## 0.4.38 (newest)
- versionCode 60, armeabi-v7a
- sha256 ef83f432ca49b66676b10143c9257fbe38abdc508e61eaaa2337c6ba62d5bdc9
- city ground floor: buildings now line the block edge that faces the city centre, so every street has a shop wall instead of one plaza with a block floating in the middle
- each shop gets a whitewashed frame with a mullioned window and a door, a painted sign board with the shop's name (34 labels), and a striped canvas awning
- 208 parked two-wheelers along the kerb (built from boxes, since the ride models carry a rider)
- block pavement uses a worn concrete texture and closes the grass sliver that ran along the kerb

## 0.4.37 (newest)
- versionCode 59, armeabi-v7a
- sha256 0cde52ba91f3a724d5109f595ca285d0024d3305e118ba54a98f5b6f26946d57
- the village "Village Lanes" dirt loop is now 3.2 m wide instead of 6.5 m, and its grass skirt scales with the road (1.4 m each side instead of 2.4 m), so it reads as a lane instead of a brown slab
- probe renders with the loop forced to 12 m confirm the wide brown shapes near the chowk are this road and nothing else

## 0.4.36 (newest)
- versionCode 58, armeabi-v7a
- sha256 7774b89696c2ab9f175f31546161fb8445e4a0dd365f6b9a2e446aaeb63d84ea
- every flat ground triangle now carries world-space UVs, and the village lane materials use the procedural mitti texture, so the lanes and the wide road surfaces show the same grain instead of one flat texel
- probe renders confirm the big brown shapes near the chowk are the "Village Lanes" road from WorldLayout (6.5 m wide closed loop) seen along its length, not stray slabs

## 0.4.35 (newest)
- versionCode 57, armeabi-v7a, 38,487,675 bytes
- sha256 0f8f6fb94b4622f8eb4d55d2b4558ee91d289b3aac860835682e4908726525d9
- dirt roads and every dirt surface now carry a procedural mitti texture (256 px, FastNoiseLite coarse + fine grain, generated in code, no asset, free), so a wide road at a grazing angle reads as ground instead of flat paint
- worn track band down the middle of each dirt road

## 0.4.34 (newest)
- versionCode 56, armeabi-v7a, 38,487,675 bytes
- sha256 9af31c77be4934fef7f69778c57fd8036cc9b13b8713fd4c0192034e12188d6c
- dirt roads are now stroked with a mitred ribbon, so the width stays constant through a turn instead of fanning out
- junction discs (9 m dirt core + 11.6 m grass ring) laid where two dirt roads meet; each arm stops 9 m short of the node so no triangle can fan into the junction
- dirt roads get their collision body back (0.4.33 skipped it)
- treeline canopy brought down to 0.40-0.74 of tree height so distant trunks no longer read as plantation columns

## 0.4.33 (newest)
- versionCode 55, armeabi-v7a, 38,483,579 bytes
- sha256 4003c9c70648e3b247e44516a7e6eae8551b4f0a92d7de98a298d47dfab4fa43
- village dirt roads (WorldLayout): grass skirt ribbon 2.4 m wider than the road on the ground material, road core sunk to 4 mm, each road staggered 0.7 mm apart so overlapping ribbons stop z-fighting; dirt tone lightened to #9a7a55 so it differs from the lane brown
- treeline: front rows deep green, back rows cooler blue-green, wider size spread, rows run to z 640 so the last city block is hidden from the village road
- junction wedge/comb at the chowk: smaller but not gone

## 0.4.32 (newest)
- versionCode 54, armeabi-v7a, 38,483,579 bytes
- sha256 77dd860298bdfa02604f56e4e866c680c0da503c824e89c3b91ff32f6801c8fe
- village lanes: deep kacchi-mitti brown (#8a6a4a), two wheel ruts, darker rim, grass fade band; neighbouring lanes use two dirt tones
- dirt roads lifted 2 cm off the ground plane (the comb of stripes along every road edge was z-fighting with the ground)
- dirt road colour matched to the lane brown (the dark floating slabs near the chowk were these roads)
- aangan pads: hard 7 cm boxes replaced by round packed-earth patches that fade into grass
- pale 33 m ridge mesh deleted; four dense rows of broadleaf trees (275 trees, 2 draw calls) now stand between the village and the city
- sun raised to 54 deg, shadow opacity 0.68 (long hard shadows read as dark slabs)

## 0.4.31 (newest)
- versionCode 53, armeabi-v7a, 38,483,579 bytes
- sha256 397185081020d372b0e5507be927e606df144fb281410f3f37ed1008b91cf44d
- village lanes: outer band is now the same textured grass material + world UVs as the ground, mid band narrowed - lane edges fade into grass instead of reading as a green/black stripe
- chowk bands lifted 12 mm off the lane ends (rim dashes gone)
- north ridge: finer heightfield (9 m step) and stronger crest variation
- compound wall: 0.62 m thick, sunk base, plinth + coping, gate halves meet the posts

## 0.4.30 (newest)

- versionCode 52, armeabi-v7a, 38,479,483 bytes
- village ground: 210 irregular grass/dirt blobs with vertex-colour blend (no straight patch edges), patch tones strengthened
- kacchi lanes: brown core with a 1.1 m grass-coloured skirt and variable width 1.25-2.1 m, so the edge fades into grass instead of a hard line
- lane quads given explicit up normals and per-lane height offsets: removed the saw-tooth z-fighting where lanes cross
- compound wall: sunk 0.28 m into the ground (base y 0.72, height 1.68), road side split into two halves meeting posts at the gate, so the wall closes and its base sits in the soil
- north ridge (two spans, 26-32 m) across the top of the village with the road gap kept: hides the city blocks that used to show over the tree belt

## 0.4.29 (newest)

Village (Rampur) ground and village cues, per the owner's order:
- Lane network: every house pad now joins its two nearest neighbours and the central chowk, so the
  village has a jaal of packed-earth lanes instead of one stub per house. Chowk is a packed-earth
  circle where they meet.
- Ground itself: 420 small rotated patches in six low-contrast greens break the single flat lawn;
  fields got a soil base under the crop rows.
- Electricity: 18 concrete poles along the lanes with crossarms and three sagging wires per span
  (four segments each), plus a tree belt across the north edge.
- Compound walls: 1.5 m mud walls with a real gate opening, two gate posts, on all four sides.
- Skyline: a 33 m earth ridge with two tree rows between the village and the city.
- Harness: fp.gd now prints HUDRECT lines for the HUD column when IBS_HUD=1.

Still open: buildings at the village's north-east (x ~ -520, z ~ 80) still show above the tree
belt from inside the village. Not fixed, not claimed fixed.

## 0.4.28 (newest)

- HUD left column rebuilt as one container: minimap, then the clock/weather/zone panel, then the
  fuel/condition/nitro panel, with a fixed 12 px gap. Measured at 960x540, 1280x720 and 1920x1080:
  minimap y 18..194, info panel 206..321, bars panel 333..488 - no overlap at any size.
- Info and bars sit on dark rounded panels now, so the text stays readable over sky and road.
- Minimap disc centred on the left edge of its box so it lines up with the panels below.

## 0.4.27 (newest)

- Traffic bodies rebuilt: car and truck now have a real cabin with a dark window band on every
  face, two headlights at the nose corners and red tail lamps at the back.
- Truck gets its own shape: chassis, tall cargo body behind, cab up front with windscreen.
- Wheels sit on the road instead of sinking 9 cm into it and into the body.
- Vehicles no longer spawn on top of each other: overflow cars clear 12 m from the cars already
  on that road, recycled cars clear 14 m, and the recycle spot is computed from the true arc
  length of the circuit point instead of an approximation.
- Follow gap widened from 9 m to 16 m (stop short at 8 m) so a queue at a red light does not
  pile into the car in front.
- Headless audit (quality 1, 120 s ride, 16 vehicles): 0 same-road overlaps, min pair gap 7.00 m,
  0 wrong-side or wrong-direction vehicles in the player's lane, ~9 vehicles within 150 m on average.

## 0.4.26 (newest)

- Item 4, traffic. The road the player is actually riding now gets the traffic: the nearest circuit
  is filled first, from 14 m out to 130 m, then the other roads take the leftovers. Before this,
  spawn points were spread over all 28 circuits and the street ahead was usually empty.
- Both lanes are filled, alternating, and the minimum gap is counted inside a lane only. Cars in
  the opposite lane are 7 m sideways away and that is exactly what the chase camera can see
  beside the rider; the queue straight ahead sits behind his back.
- Recycled cars come back on the player's own road, about 110 m ahead, instead of a random
  circuit anywhere in the city.
- Bug fixed while doing this: a recycle that could not find a point ahead used to drop the car at
  a random point, often beyond the recycle distance again, so its meshes were rebuilt every frame
  until the game crawled. It now leaves the car alone.
- Quality 1 (the 3 GB phone default) traffic 10 -> 14, peds 12 -> 14.
- Same as 0.4.25 otherwise. Still no phone test.

versionCode 48, armeabi-v7a, 38,441,879 bytes
sha256 05e337cf77c948b4bccae10d60e125d4648cadd7480975187e7cb1d93b5a9fe7

## 0.4.25 (newest)

- First-person hands rebuilt as hands, not blocks: palm on the grip, four two-segment fingers
  curling over the front of the grip, thumb wrapping the near side, forearm rising from below.
- Handlebar mode (closest camera): forearms hidden there, they read as dark wedges in the corners
  and the road is what matters; camera moved back to (0, 1.26, 0.68) so the palms stop filling
  the frame. Helmet and Rider modes keep the full arm.
- Rider mesh is hidden in first person (verified: Rider_mesh vis=false); the blue shape at the
  bottom of the first-person frame is the bike body at the bar/tank group (Steer_mesh), not the helmet.
- Same as 0.4.24 otherwise. Still no phone test.

versionCode 47, armeabi-v7a, 38,437,783 bytes
sha256 523b5259d894f628e470789ec95d49820e660b54dd994b36d70297facb367a1e

## 0.4.24 (newest)

- Item 3, first-person camera. Rider mesh hides in first person; forearms + leather gloves now
  hang off the bike on the grips, so the view is never empty air. Gloves brown, not black, so they
  read on dark grips and shadowed road.
- Three first-person modes retuned: Rider (1.30 m, 0.34 m back), Helmet (1.36 m, 0.28 m back,
  visor vignette), Handlebar (1.20 m, 0.52 m back, bars fill the lower half).
- Hands are built for both bike paths: the glb bikes and the 7 parameter-built bikes.
- New debug harness `scenes/fp.tscn` renders the real in-game camera for any mode.
- Same as 0.4.23: contact shadow, light pass, rider palette. No phone test yet.

versionCode 46, armeabi-v7a, 38,437,783 bytes
sha256 e222895a7fd1005ce70667a90767ed9d04b2f1fe55bbe506a024dd687075c2a9

## 0.4.23 (newest)
- Contact shadow ab sach me dikhta hai. Pichhla 0.4.22 wala patch render hi nahi ho raha tha: vertex colour ne material ko safed kar diya tha, aur patch model ke AABB se jagah le raha tha jo tree me aane se pehle identity deta hai. Ab teen halke discs (0.38 / 0.20 / 0.09 alpha) fixed 3.5 cm height par - tarmac par bhi bike zameen par baithta dikhta hai.
- versionCode 45, armeabi-v7a, 38,433,338 bytes.

## 0.4.22 (newest)
- Bike ke neeche halka contact shadow (ek unshaded patch). Model ke apne sabse neeche wale point se jagah nikali jaati hai, isliye har bike par sahi baithta hai.
- Raat me street lamps jalne par bhi headlight ka beam road par dikhta hai (verify kiya).
- versionCode 44, armeabi-v7a, 38,433,338 bytes.

## 0.4.21 (newest)
- Din ab 19:00 tak chalta hai (pehle 17:20 par hi raat ho jaati thi). Dopahar ki roshni zyada der, shaam ka rang asli jaisa.
- Sadak ka rang thoda halka - shadow ab tarmac par dikhti hai (pehle kaale par kaali).
- Sheher ke har street lamp ke neeche raat ko roshni ka pool (ek hi draw call me saare pools).
- Bike ki headlight ab lamp ki asli height par hai aur thoda neeche aim karti hai (pehle zameen se hi shuru ho rahi thi).
- Raat ko 8 ke bajaye 6 street lights jalte hain, taaki headlight ka beam renderer ki light limit me phanse nahi.
- versionCode 43, armeabi-v7a, 38,433,338 bytes.

## 0.4.20 (newest)
- Rider clothing colour now picks itself from the bike paint: dark bike -> lighter rider, bright bike -> dark rider. Cheetah's rider no longer blends into the red fairing, Sultan's rider no longer vanishes on the black bike.
- Rider sits down on the seat (hip height fixed) instead of hovering above it.
- versionCode 42, armeabi-v7a, 38,420,328 bytes.

## 0.4.19 (newest)
- versionCode 41, armeabi-v7a only, 38,420,328 bytes
- sha256 `c5b24adc6648ca7241520c87b3a15686da16f1f789d334c5fae1ede9e592227d`
- seven of the eight bike glbs were broken in game: authored in another frame, so the bike lay on its side with wheels in the air and the rider sprawled next to it. Those files are now rejected by a wheel test (both wheels at the same height, one radius above the road, wheelbase along z) and that bike is built from its parameters instead. Every bike now renders a complete, upright bike with a rider.
- the rider for glb bikes is now placed from the bike's own geometry (wheel radius, rear wheel, handlebar ends) instead of from the baked rider mesh, and the baked rider is hidden.
- gully_100 still uses its glb (it passes the wheel test) and looks unchanged.

## 0.4.18 (newest)
- versionCode 40, armeabi-v7a only, 38,420,328 bytes
- sha256 `855e7da912f1435e39292c0dc209f9be0308162e8aff6ee735cdff4cd17526be`
- rider posture: the glb rider is one baked mesh with straight elbows and knees, so it read as a coloured mannequin. This build builds a posed rider instead: knees bent about 95 deg with the boots on the pegs, elbows bent with the gloves on the grips, torso leaning forward. Joint anchors are measured off the glb rider itself (boot soles, hands, helmet top), so the pose sits on the bike instead of floating.
- safety gate: if a glb's anchors do not measure up, that bike keeps its original rider. Only gully_100 passes the gate today, so only gully_100 changes in this build.
- nothing else changed: no world, traffic or lighting work.

## 0.4.17 (newest)
- versionCode 39, armeabi-v7a only, 38,412,136 bytes
- sha256 `438019a51b8f3810776e478492034a571232ce7380cf9f58b5c7656d6b88a65a`
- rider look pass: the glb rider's jersey, jeans, gloves and boots were one pale grey mannequin (glb albedo is linear, the hex read about twice as bright). Jacket is now maroon, jeans dark denim, boots and gloves near black, so the rider reads as a person on the bike instead of a grey blob.
- fallback (non-glb) rider also got shoulder caps, boots, gloves and thicker arms.
- nothing else changed: no world, traffic or lighting work in this build.

## 0.4.16 (newest)

- versionCode 38, armeabi-v7a only, debug-signed.
- City street furniture: a bus shelter on every third city block, on the pavement edge facing the
  road, and a bin at two corners of every block. The pavements were empty before, so a street read
  as a road between blocks.
- Chevron boards are off-white now (#d9d7cf) instead of pure white, which was glaring in daylight.
- Verified: a street-level shot down a city road shows the shelters standing on the pavement on both
  sides. Verified: the chevron board shot still shows the three black chevrons on the lighter board.
- Not verified: the bins are 0.5 m and do not read at that distance, and no build has run on a phone.

## 0.4.15 (newest)

- versionCode 37, armeabi-v7a only, debug-signed.
- Ghat chevron boards now show real chevrons: three black V marks per board, each pointing the way
  the road turns at that bend (the sign of the turn is computed per bend, so a right-hander does not
  get a left arrow). 0.4.14 drew the two bars of each mark crossing at the centre, which produced
  X marks instead of chevrons.
- Verified: a rider-height shot 5.5 m in front of the first bend board, at 480x270, shows three
  black chevrons on the white board, pointing right, and the road does turn right there.
- Not verified: the other 17 boards were not each rendered, and no build has ever run on a phone.

## 0.4.14 (newest)

- versionCode 36, armeabi-v7a only, debug-signed.
- Ghat chevron boards fixed. 0.4.13 put them on the uphill side of each bend, where the rock cut is
  higher than the road, so each board was buried and only its top edge showed - the white strip
  lying on the grass that showed up in the check shot. They now stand on the valley side, on the
  ground at that spot, 4.0 x 1.6 m with three 38 cm chevrons, on two posts.
- Verified: a daytime shot 28 m up the road from the first bend shows the board standing on its post
  with the dark chevrons on its face. Close-range shots from 12 m kept timing out in the software
  renderer, so the board has not been seen from 12 m.
- Still not verified: how it looks at real rider height, and no build has ever run on a phone.

## 0.4.13 (newest)

- versionCode 35, armeabi-v7a only, debug-signed.
- Ghat: white chevron boards on the outside of all 18 hairpin bends, so the bends have a daytime
  marker. Until now the ghat only had lamps at the bends, and a lamp is invisible in daylight.
- Verified: 18 boards placed (build log), boards render in a daytime shot of the first bend.
- Not verified: the black chevron bars at rider height, and the phone has never run any build.

## 0.4.12 (newest)

- Hazard boards on the four ring-road corners. The ring turns 90 degrees at each corner and at night the outside of the turn was a black edge with grass beyond it. Three white boards with black bars now stand on the outside of each corner, facing the approach. Verified in a render from the corner approach before enabling them.
- Renders of the far corners need a smaller window (--resolution 640x360); at 1280x720 the software renderer did not finish in 70 s and I mistook that for a code hang.

APK: ibs3d-0.4.12-armv7.apk, 38,407,881 bytes, sha256 6326b717ee8d003349628892887b1f2b1dbd9c57abd1d977f970905928204efa, versionCode 34.

## 0.4.11 (newest)

- Junction direction boards. The nine signalised crossings had traffic lights and nothing else - no name, no direction. Each approach now has a green board on the footpath (CITY CENTRE, OLD CHOWK, SADAR BAZAR and so on), so there is something to aim at while riding through town.
- Written but not shipped: hazard boards for the four ring-road corners. No render has shown them yet, so they stay switched off rather than going out unverified.

APK: ibs3d-0.4.11-armv7.apk, 38,407,881 bytes, sha256 81764461230cbe02a84b5e425e1876d7d549b771e060e43908afaeab6a1ebb62, versionCode 33.

## 0.4.10 (newest)

- Market stalls moved off the road. They used to sit on a ring 46 m from the city centre, which dropped four of them in the middle of the carriageway - from a rider's seat it looked like an orange stall frame standing in the lane. They now sit on the pavement of a block, opening toward the street.
- Also re-checked traffic from rider height in the city and on the highway: traffic is present in both. The vehicle meshes are fine - an isolated render of a truck from three angles is solid, so the "hollow truck" I first suspected was this stall all along.

APK: ibs3d-0.4.10-armv7.apk, 38,407,881 bytes, sha256 75b4d205a66194722b2a40ae2457ad2ad63d67a8b896ac779dd7f5ecbb788941, versionCode 32.

## 0.4.9 (newest)

- Ghat hairpin lamps. The hill road had no light at all, so at night it was a black void. Every bend now has a lamp post on the valley side (95 lamp spots total, the street-light pool only ever lights the nearest 8 to the bike, so no extra cost) plus a warm pool on the tarmac that shows at night only.
- Two fixes found by rendering: the first placement put the lamps behind the rock cut, so the heads glowed and the road stayed black; and an unshaded pool disc has to be hidden in daylight or it reads as a painted circle.

APK: ibs3d-0.4.9-armv7.apk, 38,403,412 bytes, sha256 5b6dc64c7816aba6f45c1e3c2608f2ad66a02993a73a092d990e9b4881369b77, versionCode 31.

## 0.4.8 (newest)

- Highway verges. The tarmac ran straight onto grass; now both highways have a gravel shoulder 2.6 m wide, white edge posts every 30 m and a palm/brush tree line set 9-22 m back from the carriageway. One mesh for the shoulders, one for the posts, trees through the batcher.

APK: ibs3d-0.4.8-armv7.apk, 38,399,316 bytes, sha256 96d6d463dd1bd480823313a568cfb409dfbcb4283de3773f432a26dbd21cc45e, versionCode 30.

## 0.4.7 (newest)

- Village ground: every house now has a swept dirt courtyard in front of it and a lane running from that courtyard toward the village centre. Raw grass between the houses made the village read as houses dropped on a lawn.
- All the courtyards and lanes are one merged mesh with double-sided faces (the lane quads are built from a direction vector, so half of them vanished when culled).
- Village palms now scale by height instead of footprint, so the trunks are the right thickness.

APK: ibs3d-0.4.7-armv7.apk, 38,399,316 bytes, sha256 6fcb459db64a011bc349763e199b33e7022047f2214d1bfd1c750385de03b740, versionCode 29.

## 0.4.6 (newest)

- Industrial estate detail pass. Every plot was a bare concrete apron with two sheds; each now has a fenced perimeter (posts every 5 m, three rails), a row of shipping containers in five colours (some stacked two high), drum stacks by the sheds, a hedge along the inside of the fence and two yard lamps.
- All of it is merged into a handful of meshes per plot (fence one mesh, one mesh per container colour, one for drums), so the whole estate costs about seven extra draw calls per plot.

APK: ibs3d-0.4.6-armv7.apk, 38,395,220 bytes, sha256 7e70154956c3cdbf13b99e502f43e686d94c268b42d3592e5023677e7275c523, versionCode 28.

## 0.4.5 (newest)

- City streets got palms along both pavements of every block (about 150 trees) and shop awnings over the ground floor of the commercial buildings, so a street is no longer a grey road between bare walls.
- The night-glow window quads are hidden in daylight. They sit a few cm off the wall and do not line up with the windows painted into the facade texture, so in the day they read as black squares stuck on the buildings. Night is unchanged: the same quads still light up.
- New `_place_model_uniform()` scales trees and poles by height. `_place_model()` scales by footprint, which turned a 0.17 m wide palm into a 30 m tree with a 4 m trunk.

APK: ibs3d-0.4.5-armv7.apk, 38,395,220 bytes, sha256 c6669dbbdcec342f1d8dbd214542ac4809943cdacb0462e32aa581351cfa4958, versionCode 27.

## 0.4.4 (newest)

- Nature props now use a real palette: the kit's leaf material (0.45, 0.93, 0.87) rendered turquoise and its rock/trunk material (0.95, 0.74, 0.62) rendered salmon. Both are swapped for green and stone before batching, so every palm, bush, grass tuft and boulder on the map changed colour.
- Four of the five scatter tree paths and both ghat pine paths named assets that do not exist in the kit, so they were silently skipped. They now point at assets that exist (four palm variants, boulders, brush), and a missing model now raises a warning instead of vanishing.
- Ghat slope: grass tufts and brush along both shoulders of the mountain road, boulders uphill. The mountain terrain colour ramp was pushed higher so the road at ~118 m runs through scrub and earth instead of bare grey.
- Village square has trees again (its tree path was also missing).

APK: ibs3d-0.4.4-armv7.apk, 38,391,124 bytes, sha256 d59fdb995cbba6b04f319ec09259d9fc3e1d1f012eb3c3fa10c1448da80afe1b, versionCode 26.

# Indian Bike Simulator 3D - test builds

- File: ibs3d-0.2.0-armv7.apk
- Version: 0.2.0 (versionCode 2)
- Package: com.zamastudio.indianbikesimulator3d
- ABI: armeabi-v7a only (32-bit; for 2-3 GB phones)
- Size: 47236662 bytes
- sha256: 0481277765fc23ad262a007af412c636078598695e93f692456e3a5a13879036
- Signed: yes (debug keystore, apksigner)
- Renderer: gl_compatibility
- Built: 2026-12-26 with Godot 4.8 stable

## 0.4.3 (newest) - 26 Dec 2026, 15:03 IST
- File: ibs3d-0.4.3-armv7.apk
- Version: 0.4.3 (versionCode 25)
- Size: 38377753 bytes
- sha256: 5d10418051981d42464b0a65970c46d35aa23d43af7d6ccffa8ab68f938d52ad
- Lit windows at night: real window quads on every building face (about a third left dark), unlit by
  day and glowing warm after dark; the walls swap to a darker night tile at the same time.
  Verified by render at 21:00 (build/q_win_night4.png) and by day (q_win_day4.png), same buildings.

## 0.4.2 - 26 Dec 2026, 14:12 IST
- File: ibs3d-0.4.2-armv7.apk
- Version: 0.4.2 (versionCode 24)
- Size: 38373296 bytes
- sha256: e81719e693d91f366e943ff8f9dbe882008d174dbfc39951996f640032d6c081
- Camera mode 3 (Helmet) no longer shows an empty view: it keeps the Rider cockpit framing
  (bars + both mirrors in the lower frame), tightens the fov by 5 degrees and adds a soft visor
  vignette drawn under the HUD. Verified by render: build/q_helm2.png (Rider) vs q_helm3e.png
  (Helmet), same bike, same spot.

## 0.4.1 - 26 Dec 2026, 12:52 IST
- File: ibs3d-0.4.1-armv7.apk
- Version: 0.4.1 (versionCode 23)
- Size: 38368478 bytes
- sha256: 959ac103a545b8fda2925a58d4712becb5f5b6d6627a74f042b12ab526ece6cd
- 12 lamp posts added in the village (one per house, on the lane side). The street-light pool now
  reaches them: verified 8 lights on at village lamp positions with the bike parked in the village.
- Night visibility pass from 0.4.0 is included.

## 0.4.0 - 26 Dec 2026, 12:45 IST
- File: ibs3d-0.4.0-armv7.apk
- Version: 0.4.0 (versionCode 22)
- Size: 38359564 bytes
- sha256: 8b464929fc18c62c20ae196f8a02b3ce6aa53c88a8dd600b667f68a1b868451d
- Night visibility pass: sky ambient at night 0.06 -> 0.11, moon light cap 0.32 -> 0.42, street lamp
  light energy 2.8 -> 4.2 and range 17 m -> 21 m. Daytime values untouched.
- Verified by render: build/q_n_cityB.png (before) vs build/q_n_cityC.png (after), same camera at 21:00.

Test build, not a release. Install and report whether it runs.

## 0.2.1 (newer)

- File: `ibs3d-0.2.1-armv7.apk`
- Version: 0.2.1 (versionCode 3)
- Size: 48,737,277 bytes
- sha256: 5e864c148f4bdc95756c310f30f3ee9dd7fdde78ab5b73605de19bb224b1658a
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Built: 2026-12-26, Godot 4.8 stable
- Changes: tiling grass ground, deeper building colours with a denser window grid, no texture
  smear on buildings (triplanar off), compact objective pill, village minimap shows the houses and
  the pond, village dirt yards and lane, no tree in front of the spawn camera, no dark disc in the
  sky (second light's sky disc removed).
- Not tested on a phone yet.

## 0.2.2 (newest)

- File: `ibs3d-0.2.2-armv7.apk`
- Version: 0.2.2 (versionCode 4)
- Size: 38,329,103 bytes (smaller: build screenshots and docs are now excluded from the export)
- sha256: ea1e72040e5bc462c956ab94967a2194540d2867efd439b19b7cbde5dedeaad4
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes: traffic now spawns on the roads ahead of the player so the street is not empty at the
  start; sky disc from the second light removed; no tree in front of the village spawn.
- Not tested on a phone yet.

## 0.2.3 (newest)

- File: `ibs3d-0.2.3-armv7.apk`
- Version: 0.2.3 (versionCode 5)
- Size: 38,329,103 bytes
- sha256: 31acc193f9280080622a5b7e9b0a1a7243a572c953fc0df5c60bf94042aad298
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes: village houses pulled into a ring 26-72 m around the spawn (24 houses, smaller scale)
  so the village reads as a village instead of empty fields; the village trees no longer sit in
  the spawn's forward view; only the biggest mesh of a building takes the facade texture.
- Not tested on a phone yet.

## 0.3.9

- File: `ibs3d-0.3.9-armv7.apk`
- Version: 0.3.9 (versionCode 21)
- Size: 38,359,564 bytes
- sha256: 75494cbbb85e1540b3064bd25b130a08c92c4c87e7b9cfa34686435a6e60cf21
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.8: the street lamps actually light the street at night. Every lamp post recorded
  its head position while the world was built; at night a small pool of 8 lights (fewer on the Low
  preset) is moved to the lamps nearest the bike every 0.4 s, so the cost stays flat instead of one
  light per post. Lights are off in daylight.
- Verified with a fixed-camera night A/B (`build/q_nightA.png` before, `build/q_nightC.png` after):
  walls, verges and the kerb beside the nearest lamps are lit warm.
- Caveat: not measured on a phone, so the frame cost of 8 dynamic lights is unconfirmed on a 3 GB
  device. If the phone test shows stutter at night, the number to drop is the cap in
  `world.gd::_build_street_lights`.
- Not tested on a phone yet.


## 0.3.8

- File: `ibs3d-0.3.8-armv7.apk`
- Version: 0.3.8 (versionCode 20)
- Size: 38,359,564 bytes
- sha256: fda98b88a145494d85c2ffb9cc527d389886e0a5ea3b89ab45f36b57d5539366
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.7: the headlight and the LIGHT button now share one state. In 0.3.7 the clock
  switched the spotlight directly, so pressing LIGHT could be undone on the next frame. Now the clock
  only suggests: it turns the lamp on between 18:30 and 06:30, and the rider's own toggle overrides it
  from then on. Checked headless: at 21:00 energy 4.0, rider turns it off and it stays 0, at noon 0.
- Known gap, not fixed: the night street is still dark because the highway and city lamps are only
  emissive mesh heads with no light behind them. That is the next piece of work.
- Not tested on a phone yet.


## 0.3.7

- File: `ibs3d-0.3.7-armv7.apk`
- Version: 0.3.7 (versionCode 19)
- Size: 38,355,107 bytes
- sha256: c3328eae405309b857582264f0c7c7c34fdf32c7ecf608cc2b217a42353154e6
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.6: the bike has a headlight. It was built into the model but its light energy was
  set to 0 and nothing ever switched it on, so riding after dark was blind. It now comes on between
  18:30 and 06:30 game time and is off in daylight.
- Not tested on a phone yet.


## 0.3.6

- File: `ibs3d-0.3.6-armv7.apk`
- Version: 0.3.6 (versionCode 18)
- Size: 38,355,107 bytes
- sha256: fbc782ba0596c86a46f0274978018d7fabb71bddedea4f1ec08fcd5ff3ff0128
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.5: two things.
  1. The village gate was standing 90 m off the village road, so nobody ever drove through it. It now
     sits on the road at (-548, 0, 182.6), turned to span the carriageway, with a "RAMPUR VILLAGE"
     name board on the lintel.
  2. Every surface colour we build ourselves (roads, kerbs, footpaths, concrete, rock, markings) was
     being fed to the material as an sRGB value where the engine reads linear, so they rendered about
     twice as bright - the village road was coming out pure white. Colours are now converted, so roads
     read as proper asphalt and concrete. Buildings and grass are unaffected (they use their own
     textures/materials).
- Not tested on a phone yet.


## 0.3.5

- File: `ibs3d-0.3.5-armv7.apk`
- Version: 0.3.5 (versionCode 17)
- Size: 38,355,107 bytes
- sha256: 40a9d892484a6a1e4a7e6cdf7e81a808aee7996a5e7a4b48f58dd1e8a60c686b
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.4: a "REST STOP" board on the verge just before the rest area at z=1150, so the
  stop is visible from the road instead of being a bare canopy in a field.
- Not tested on a phone yet.


## 0.3.4

- File: `ibs3d-0.3.4-armv7.apk`
- Version: 0.3.4 (versionCode 16)
- Size: 38,355,107 bytes
- sha256: 3c27a545ac2fe9a9eb3a282bb1fe584e7ff882e97e47b255fdf4298506da3289
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.3: a crash now kicks the camera. Before, the only shake was the steady
  speed-based jitter, so hitting a wall looked like nothing happened. Measured with a real crash in a
  headless harness: camera jitter 0.0059 m at rest, 0.212 m right after the hit, decaying back within
  about half a second. Respects the Camera shake slider (set it to 0 and there is no impact kick).
- Not tested on a phone yet.


## 0.3.3

- File: `ibs3d-0.3.3-armv7.apk`
- Version: 0.3.3 (versionCode 15)
- Size: 38,350,654 bytes
- sha256: 9903d3b6f62ddb6e4c68759a6ddf6d7a62e303b9698863d4f92f77ebc703f362
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.2: engine force curve fixed. The old formula cut power as speed rose, so the
  Gully 100 topped out at 68.5 km/h against its own 92 km/h spec. Measured on flat asphalt, same
  build: 0-30 now 1.88 s, 0-60 6.10 s, top 91.0 km/h (was 0-60 9.90 s, top 68.5). Braking from
  80 km/h: 2.30 s, 25.8 m. Nitro now actually applies: 0-60 2.30 s, top 96.6 km/h.
- Not tested on a phone yet.


## 0.3.2

- File: `ibs3d-0.3.2-armv7.apk`
- Version: 0.3.2 (versionCode 14)
- Size: 38,346,201 bytes
- sha256: cb8af6220b3011d11e16d020a24cf10c57ac14bf149be31de0064db174441079
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.1: two bus shelters on the highways (northbound at z=640, southbound at z=-560) -
  three walls, roof, bench, concrete apron and a lit "BUS STOP" fascia sign, open side facing the road.
  Green "INDUSTRIAL ESTATE" entry board where the spur leaves the ring road at x=420, z=180.
- Not tested on a phone yet.


## 0.3.1

- File: `ibs3d-0.3.1-armv7.apk`
- Version: 0.3.1 (versionCode 13)
- Size: 38,342,105 bytes
- sha256: d11729b98c8d168c86cdbdd58ec6bc558ae93c66d5624553d9ba542a3dbaef56
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.3.0: zone entry boards - a green highway board on two posts at the start of NH-44
  ("NH-44 HIGHWAY") and before the ghat ("GHAT MOUNTAINS"), text rendered in 3D. White kilometre
  stones with black caps along the highway shoulder every 200 m.
- Not tested on a phone yet.


## 0.3.0

- File: `ibs3d-0.3.0-armv7.apk`
- Version: 0.3.0 (versionCode 12)
- Size: 38,342,105 bytes
- sha256: a2c2eb81f51409af2ca467f86ef2778a31a526d280d7fea642fb837e09d393b2
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes since 0.2.9: the ghat/valley side of the mountain road now has rocks and scrub spilling
  down the slope (rock_largeA/C, rock_smallA, plant_bushLarge) instead of bare terrain; the fog
  haze colour is a deeper blue-grey, so distant ridges separate from the sky instead of going white.
- Not tested on a phone yet.


## 0.2.9

- File: `ibs3d-0.2.9-armv7.apk`
- Version: 0.2.9 (versionCode 11)
- Size: 38,342,105 bytes
- sha256: b77f840ddb9759edb156fa5fb8c09571626493b1e2b796c704d6d0d2e9931a09
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes: ghat zone detail. Terrain now has folds instead of being one smooth ramp; its vertex colours
  are fed to the shader in the right colour space, so the slope is not washed out any more; the road has
  a solid rock cut face on the uphill side; the delineator posts and the parapet moved to the valley side
  of the road instead of always the same side.
- Not tested on a phone yet.


## 0.2.8

- File: `ibs3d-0.2.8-armv7.apk`
- Version: 0.2.8 (versionCode 10)
- Size: 38,337,652 bytes
- sha256: d70bc9ceae1c8fd1f6aa8a9c3a204fac3ad85746006854311235748d4474bcbb
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes: mountain terrain is now drawn from both sides, so the ghat zone can no longer disappear when
  looked at from above.
- Known open issue: the ghat still looks flat from the bike at eye level. Being worked on.
- Not tested on a phone yet.


## 0.2.7

- File: `ibs3d-0.2.7-armv7.apk`
- Version: 0.2.7 (versionCode 9)
- Size: 38,333,556 bytes
- sha256: 041f29f99980498e391b16991ddb462ebeb8b72592b3c0a3e9fc8cec8bdd31ad
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes: mountain terrain faces were wound the wrong way round and disappeared when looked at from
  above. Fixed, so the ghat zone now has ground, slope and roadside posts instead of a flat empty plane.
- Known open issue: the mountain view from the bike still looks flat; the road corridor and the coarse
  terrain grid still fight each other. Being worked on.
- Not tested on a phone yet.


## 0.2.6

- File: `ibs3d-0.2.6-armv7.apk`
- Version: 0.2.6 (versionCode 8)
- Size: 38,333,199 bytes
- sha256: 84328bf351d7dce160ab3a3b5818143c4f5ddead6c96c98183e2c34cfb0db3cd
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes: handlebar detail - rubber grips, chrome bar ends, brake levers, mirror stalks and mirror
  heads that turn with the steering. Camera mode 4 ("Handlebar") now sits at the rider's eye line,
  slightly behind the bars, so the bars and mirrors frame the road instead of one grey slab.
- Not tested on a phone yet.


## 0.2.5

- File: `ibs3d-0.2.5-armv7.apk`
- Version: 0.2.5 (versionCode 7)
- Size: 38,329,103 bytes
- sha256: ea38b21ed60a55d7fb7f4558063e731a77f9a0361eef910094d6489703a1978d
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes: city, ring and industrial roads now have a raised concrete footpath along both edges
  (17 cm kerb face + 1.5 m walkable strip), so the road no longer just ends in flat asphalt. City
  blocks also got a raised plinth strip around each block.
- Not tested on a phone yet.


## 0.2.4

- File: `ibs3d-0.2.4-armv7.apk`
- Version: 0.2.4 (versionCode 6)
- Size: 38,329,103 bytes
- sha256: 35f2f369c2b4de2ac19f364bf37edd007d0add3377633c6a785b000de42604c3
- ABI: armeabi-v7a only, signed (debug keystore), gl_compatibility
- Changes: camera mode 4 ("Handlebar") no longer sits inside the front bodywork - it now sits just
  above the bars and looks slightly down, so the handlebar stays in frame.
- Not tested on a phone yet.

## 0.4.75 (vc98) - 27 Dec 2026
- APK: 34,179,185 B, sha256 0d2ec30e242fec67f6448823d6f90df5f6838d882abc193d8529f9c99e759002
- Web zip: 17,399,028 B, sha256 b4d536ca43149a5565f7ed39d259005eecaee89957636d4b243720b83ee05a12
- New in this build: car door shut lines, building corner pilasters + panel joints + per-building
  concrete tone, wheel rims (rim face + 5 spokes + hub), and a pinned world seed so the city layout
  is the same every launch (seed 20261222 - the layout differs once from older builds, then stays).
- Cost note: draws 677 (655 target se 22 upar, jaan-boojh kar, rims ke liye). Primitives 790,243.
- Payload: 260 files, 28 gdc, 0 dev/test scenes (dev scenes and scripts/tools are excluded from the
  export filter). Only world, garage, boot and main_menu scenes are packaged.
- versionCode 98 (97 was built but never shipped), versionName 0.4.75, package
  com.zamastudio.indianbikesimulator3d, armv7 only, signed v2+v3.

## 0.4.80 (vc103) - 30 Dec 2026
- APK: `ibs3d-0.4.80-vc103-armv7.apk`, 35871332 B, sha256 c0cfe2b5dafcaf6996192df0e68419d621b5deb732c2e41574b7359a5bd1a389
- Far mountain: the haze over the ridge used to saturate to one flat colour, so the mountain read as
  a grey slab. It now keeps 40% of its own albedo and grades by height (base 0.72x, crest 1.12x).
- Far mountain: the mesh ended on a vertical wall at both x ends, which is why the ridge looked cut
  off. Both ends now taper into the ground over 170 m.
- versionCode 103, versionName 0.4.80, armv7 only, signed.
- Not tested on a phone yet.

## 0.4.81 (vc104) - 2 Jan 2027
- APK: `ibs3d-0.4.81-vc104-armv7.apk`, 35916388 B, sha256 d1c9936ef34de6656ae40202fa6f3f7c2a826f88fdcba8fa3cb487d5e867e1e6
- Shopfront rule is now general: every building face whose normal points at a road gets a front
  (front width taken from the scaled AABB, not the min-ratio foot). Build log asserts it:
  SHOPFRONT buildings=108 fronts=432 expected=432 missing=0.
- Shutters now sit proud of the wall (5.5 cm outward sign error fixed) - reads as a shopfront at 45 m.
- Road patches: raised to y 0.095 (they were under the asphalt) and re-toned light-only (1.0-1.6),
  so the tone delta is visible instead of a black-on-black no-op.
- Shoulder asphalt ribbon now starts at the kerb (+0.12) instead of covering the left footpath
  paving; the footpath paving, kerb and nali are visible from a rider's angle.
- Also in this build from earlier tonight: window trim + plinth, thicker poles with texture,
  corner shops, concrete footpath with 6 px joints, asphalt shader, shadows A/B fix.
- versionCode 104, versionName 0.4.81, armv7 only, signed.
- Not tested on a phone yet.

## 0.4.82 (vc105) - 2 Jan 2027
- APK: `ibs3d-0.4.82-vc105-armv7.apk`, 35920484 B, sha256 585e4d91d3a99ffa2618983d85cf8de477f3ea551209120d411d849ef6e12952
- Traffic is batched: every (kind, part) is one MultiMeshInstance3D instead of one MeshInstance3D
  per part per vehicle. Draw calls at the CAP camera 590 -> 527, traffic's own share 91 -> 28.
  Same meshes, same materials, same paint per car (Body paint moved to per-instance colour).
  A/B on one camera with a fixed traffic seed: 207 of 504,000 pixels differ, cars in the same
  places with the same colours. Cost: MultiMesh draws all instances regardless of per-vehicle
  frustum culling, so primitives at the street camera rise about 95k (CAP +892).
- Wires: every run of poles now gets a terminal pole at its last point; before, the final span
  ended in mid air with no pole under it.
- versionCode 105, versionName 0.4.82, armv7 only, signed.
- Not tested on a phone yet.

## 0.4.83 (vc106) - 2 Jan 2027
- APK: `ibs3d-0.4.83-vc106-armv7.apk`, 35924656 B, sha256 32b3229f3c35128326bcf19006bf5de546a399a909c999e79a47370dbf7f3c79
- FPS overlay: big readout on the title screen with a Low/Medium/High switch, and a small in-game
  counter in the corner (FPS + preset name, Settings toggle). The phone is the only place "smooth"
  can be measured, so the number has to be readable while riding.
- Default preset is Medium (3 GB armv7 phone); High is the player's choice.
- Day sky: horizon haze plus soft clouds on a world-XZ noise shader (3 unrolled octaves, no loop,
  no texture fetch, 1 draw call; IBS_NOCLOUDS=1 removes it).
- One version number on screen (project version 0.4.83).
- versionCode 106, versionName 0.4.83, armv7 only, signed.
- Not tested on a phone yet.

## 0.4.84 (vc107) - 2 Jan 2027
- APK: `ibs3d-0.4.84-vc107-armv7.apk`, 35924656 B, sha256 9e122773a0e041170a55505818d66c3c9fb2e6e713bc56f3154215250aab6a63
- FPS badge readability only. The in-game counter was drawn with the dim label style straight on the
  scene and could not be read over a dark building, and its plate sat behind the CAM/LIGHT buttons.
  It now has its own rounded dark plate (alpha 0.75), pure white text with an outline, and sits clear
  of the round buttons. Verified on a gameplay frame at 640x400, judged at 100%.
- versionCode 107, versionName 0.4.84, armv7 only, signed.
- Not tested on a phone yet.
