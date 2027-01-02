# Credits and licences

The maps, props, textures, sky, music, interface and most sounds are made by the game's own code, apart from what is listed under Textures and Sounds. The soldiers and most guns are adapted from the free models listed below; `tools/convert.mjs` turns the original files into `public/gear`.

| What | Used for | Licence |
|---|---|---|
| [three.js](https://github.com/mrdoob/three.js) | 3D rendering | MIT |
| [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) | fast collision | MIT |
| [PeerJS](https://github.com/peers/peerjs) | introduces players of a room on ordinary websites (WebRTC) | MIT, copyright 2015 Michelle Bu and Eric Zhang |
| [postprocessing](https://github.com/pmndrs/postprocessing) | bloom, tone mapping, anti-aliasing | Zlib |
| [N8AO](https://github.com/N8python/n8ao) | ambient occlusion | CC0-1.0 |
| [Barlow Condensed](https://github.com/jpt/barlow) via Fontsource | interface font | SIL OFL 1.1 |
| [Yatra One](https://github.com/cyrealtype/Yatra-One) by Catherine Leigh Schmidt | Devanagari shop signs in Chandrapol (`public/fonts`) | SIL OFL 1.1 |
| [Vite](https://vite.dev), [TypeScript](https://www.typescriptlang.org) | build tools | MIT, Apache-2.0 |

## Models in `public/gear`
| Files | Source | Author | Licence | Changes |
|---|---|---|---|---|
| `man01`, `man03`, `man04` (soldiers and first-person arms) | [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox) | Microsoft | MIT, notice below | new pose and skeleton, recoloured, flags and name tapes removed, reduced; facial shapes joined into blink, mouth, eyes, pain and loose cloth |
| `man02` (plain uniform), `man10` (black special unit) | [Microsoft Rocketbox Avatar Library](https://github.com/microsoft/Microsoft-Rocketbox) | Microsoft | MIT, notice below | same treatment; lettering, flags, name tapes and water bag removed |
| `kit_vest`, `kit_helmet`, `kit_mask`, `kit_pack` (plate carrier, helmet, gas mask, radio pack) | [Sint 3D](https://github.com/inhabitants/sint-3d), Arsenal pack | inhabitants / Sint 3D | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | moulded to the soldiers' bodies, reduced, smaller pictures, recoloured for every suit |
| `face02`, `face05`, `face06` (more faces) | same library | Microsoft | MIT, notice below | head pictures only, fitted to the other bodies, resized |
| walking, running, sneaking, waiting, being hit: `src/bots/moves.json` | same library (recorded motion), and [Universal Animation Library](https://github.com/J-Ponzo/gltf-universal-animation-library) by Quaternius | Microsoft; Quaternius | MIT, notice below; CC0 | measured by `tools/moves.mjs` and stored as joint curves |
| `rifle` | [M4A1](https://sketchfab.com/3d-models/m4a1-33107f38b23c45cc8103768c0e961cdf) | TORI106 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | carry handle and front sight removed, split into moving parts, recoloured, textures resized |
| `pistol` | [Service Pistol](https://polyhaven.com/a/service_pistol) | Mateusz Sadek, Poly Haven | CC0 | split into moving parts, reduced |
| `sniper` | [Bolt Action Rifle 7.62](https://polyhaven.com/a/bolt_action_rifle_7_62) | Mateusz Sadek, Poly Haven | CC0 | scope and marks removed, recoloured, split |
| `jackal` | [AKM](https://opengameart.org/content/akm) | LonesomeDucky, OpenGameArt | CC0 | split into moving parts, sight rail added, recoloured, textures resized |
| `smg`, `holo`, `shotgun` | [3D Model Haven gun pack](https://archive.org/details/gun_models.7z) | Rajil Jose Macatangay | CC0 | logos and text removed, split, reduced |

The gun files were taken from the copies in [vvanghelue/mini-cry](https://github.com/vvanghelue/mini-cry), whose credits list these sources and licences.

The Sable M20 uses the receiver of `rifle` (TORI106, CC BY 4.0) in desert paint; its long front half, brake, cheek rest and legs are made in code.

## Textures in `public/textures`
| Files | Source | Licence |
|---|---|---|
| `rock`, `stonewall`, `gravel`, `sand`, `grass` | [ambientCG](https://ambientcg.com) Rock058, Bricks102, Ground103, Ground054, Ground037, recoloured in the game | CC0 |

## Sounds in `public/sounds`
| Files | Source | Licence | Changes |
|---|---|---|---|
| `guns.pack` (gunshots) | [Free Firearms SFX Library](https://github.com/buddingmonkey/FreeFirearmsSFXLibrary) by Ben Jaszczak and helpers | CC0 | cut, cleaned, levelled and mixed by `tools/recordings.py` |
| `voices.pack` (soldiers shouting) | lines written for this game, spoken by a computer voice: [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) through [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) | Apache-2.0 (voice model), MIT (program); neither is part of the game | made louder and rougher, cut |

### Microsoft Rocketbox notice
MIT License. Copyright (c) 2020 Microsoft

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Studied, no code copied
- [mshumer/Claude-of-Duty](https://github.com/mshumer/Claude-of-Duty) (MIT): screenshot testing, keeping the visible light count constant
- [Mnilax/aegis](https://github.com/Mnilax/aegis) (AEGIS Attribution License 1.0): project structure
- [0beqz/realism-effects](https://github.com/0beqz/realism-effects) (MIT) and [Ameobea/three-good-godrays](https://github.com/Ameobea/three-good-godrays) (own licence): ideas for motion blur, reflections and light shafts
- Overviews only, for night and rain ideas: [AllWeatherJS](https://github.com/maxliebscher/AllWeatherJS) (MIT), [A-Starry-Sky](https://github.com/Dante83/A-Starry-Sky) (MIT)

## Tested with, not included
The model loader was tested with `Soldier.glb` and `Samba Dancing.fbx` from the three.js examples. Neither file is part of this project.

## Files you add
Add a row for every model, texture or sound you put in `public/`: file, author, link, licence.
