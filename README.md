[![Lighting - GameSpice addon](https://raw.githubusercontent.com/gamespice-platform/lighting/main/docs/banner.png)](https://moddingcommunity.com/a/47-gs-lighting)

Lighting as data. A world's sun, ambient light, fog, sky and glow live in a dictionary that a map file, a downloaded pack, a server config or an editor can supply, and one call turns it into Godot nodes sized for the machine it runs on.

This is a [GameSpice](https://gamespice.net) addon, MIT licensed and built with Claude Code. The headless suite is `examples/lighting_selftest.tscn`. Maps in the games of [Zee's Games](https://zeesgames.com) are lit by it on live servers and in browsers, so it has seen real players, not only the test scene.

## Install

Copy `addons/gs_lighting/` and [GameSpice Core](https://github.com/gamespice-platform/core)'s `addons/gs_core/` into your project and enable gs-lighting in **Project > Project Settings > Plugins**. There are no autoloads: a rig belongs to a world, so a process can hold two.

## Use

```gdscript
var doc := GSLightDocument.from_dictionary(manifest.get("lighting", {}))
GSLightRig.apply(world_root, doc, GSLightProfile.web())
```

A map converted from another engine carries its own sun direction and colour, fog distance and sky. Reading those, instead of lighting every map with one hardcoded sun, is the main reason this exists.

Every field of a document is optional. A document with no sun keeps the consumer's default sun, and a document with a black sun means black. `has_sun` and `has_ambient` tell the two apart.

## Document and profile

`GSLightDocument` says what the world is and is the same on every machine. `GSLightProfile` says what this machine draws of it, so a low settings choice never changes the world itself.

| Profile | Tone mapping | Glow | Fog | Sun shadows |
| --- | --- | --- | --- | --- |
| `high()` | yes | yes | yes | yes |
| `web()` | yes | yes | yes | no |
| `low()` | yes | no | yes | no |

`for_platform()` picks `low()` on a phone, `web()` in a desktop browser and `high()` elsewhere. Shadows are dropped first on the web because their cost grows with the geometry in frame. Glow is a fixed cost in screen pixels. Tone mapping stays on in every tier, because Godot's default `LINEAR` only clips.

### `painted()` for hand-built worlds

`painted()` starts from the platform's tier and then adds the settings below. A world made of flat colours has nothing but the rig's light to show shape, and under the stock numbers it looks pale. `painted()` adds:

| Setting | Effect |
| --- | --- |
| `exposure`, a longer filmic shoulder | Pale floors land light grey and saturated paint keeps its colour. |
| `fill_energy`, `fill_elevation` | A dim shadowless light from the side opposite the sun, so faces turned different ways get different shades. |
| `contrast`, `saturation` | A small lift through the adjustment pass (contrast is lowered for worlds with many dark props). |
| `ambient_occlusion` | Used where the renderer has it (Forward+). |
| Renderer matching | Under Compatibility the sun, ambient, fill and exposure are lowered so both renderers look alike. |

All of these default to the old look, so existing worlds do not change.

```gdscript
var p := GSLightProfile.painted()
p.sun_shadows = true            # a small map can afford them in a browser
GSLightRig.apply(world_root, doc, p)
```

## Contact shade

The Compatibility renderer has no ambient occlusion, so a crate looks like it floats above the floor. `GSContactShade` builds one mesh of thin dark bands along every concave crease between boxes (box on floor, wall in a corner), fading out 45 cm from the crease.

```gdscript
var boxes: Array = []
for b in map_boxes:
    boxes.append(GSContactShade.box(b.transform, b.size))
add_child(GSContactShade.node(boxes))
```

- It is one unshaded draw call for a whole map and does nothing per frame. 449 boxes build in under 0.1 s.
- Each box has `casts` (glass and water do not) and `shaded` (a prop's box darkens the floor around it but gets no bands of its own).
- Boxes may be yawed but not tilted. The bands fade out beyond 40 to 70 m.

## What it can and cannot change

A baked lightmap has its light in its textures, so a directional light does not change how the baked world itself looks. The sun does light characters, props and anything with an ordinary material. For a baked world, the visible changes come from the tone map, fog, glow and background colour.

The glow threshold is under 1.0 on purpose. A baked 8-bit lightmap has nothing above white, so an HDR threshold would never bloom. Raise it above 1.0 for worlds with genuinely emissive materials.

The sky's top is the ambient colour unless the document has `"sky_top": [r, g, b]`.

## Conversion pitfalls handled here

- **Brightness is not energy.** Older BSP formats store a compiled brightness (20 to 600 across ordinary maps). The document carries it unconverted and the rig curves it against a reference.
- **Yaw handedness.** `GSLightRig.sun_rotation` builds the direction in the source convention and swaps axes once, on the vector.
- **A vertical sun** has no `looking_at`. The rig handles it, and the test asserts no `NaN`.

## Baked light for generated maps

A map built from a document at load time has nothing for the editor to bake. `GSLightBake.prepare` copies the drawn meshes into a scene with a `LightmapGI`, and the editor bakes it:

```bash
addons/gs_lighting/bake/bake.sh <project> res://<dir>
```

The plugin must be enabled in `project.godot` (it does nothing without `--gs-bake-lightmaps=`). Baking needs Vulkan: a real GPU takes seconds per map, software rendering takes many minutes. The result is one `LightmapGIData` per map. At runtime the client rebuilds the same meshes (same names, same second UV set from `GSLightmapSheet`) and attaches it:

```gdscript
var res := GSLightBake.attach(map_node, "res://lightmaps/%s.res" % id, GSLightBake.fingerprint(my_document_parts))
if res.ok:
    for lamp in my_lamps: lamp.light_bake_mode = Light3D.BAKE_STATIC   # baked, not drawn twice
```

A bake made from other geometry is refused with a warning and the live lights are used. A missing bake does the same at debug level. A headless process (a server) touches nothing.

## Test

```bash
godot --headless --path . --import
godot --headless --path . res://examples/lighting_selftest.tscn
```

## Used by

### Zee's Games

Zee's Games is a collection of games I made on GameSpice, for demonstration and for fun. They show what the platform can do, and they run on live servers you can join. Anybody can create games on GameSpice, and each addon is its own repository and can be used separately from the games and from the rest of GameSpice.

It is vendored in these games:

- [Fatal Contact](https://zeesgames.com/fatal-contact)
- [Airdrift](https://zeesgames.com/airdrift)
- [Playlot](https://zeesgames.com/playlot)
- [Buses From Hell](https://zeesgames.com/buses-from-hell)
- [Smash Copter](https://zeesgames.com/smash-copter)
- [Zombie Zone](https://zeesgames.com/zombie-zone)
- [Hide n Seek](https://zeesgames.com/hide-n-seek)
- [Prop Hunt](https://zeesgames.com/prop-hunt)
- [Murder Mystery](https://zeesgames.com/murder-mystery)
- [Deathrun](https://zeesgames.com/deathrun)
- [Wipeout](https://zeesgames.com/wipeout)
- [Dangerous Delivery](https://zeesgames.com/dangerous-delivery)
- [Look At Me](https://zeesgames.com/look-at-me)

The whole collection is at [zeesgames.com](https://zeesgames.com).

## Licence

MIT. See [LICENSE](LICENSE).
