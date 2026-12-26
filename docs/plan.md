# Backlot: plan (26 Dec 2026)

## Goal
Build an app, based on fsd-17, that turns a movie scene into a 3D scene:

- The user uploads a movie scene.
- The app creates a 3D scene from it, fills the missing parts and estimates the room dimensions.
- Generative AI adds objects, lights and shadows.
- The user can turn the camera, pan and zoom.
- Objects are segmented and can be hidden and/or replaced.
- Walls, objects and all items are textured with the movie's own pixels; unseen parts are estimated by the models (after clay).

Focus: perfect this in a limited spatial room, to make it easier for the AI. Some parts already exist in fsd-17; hmmly-* core libraries are reused.

## Workflow example (one movie frame, hand-made mock-up)
Dimensions were judged by eye and the hidden areas outlined by hand; no model produced these. Plain colour on walls marks what the frame does not show.

### 1. Input frame (faded areas hide the walls behind them)
![Input frame](img/1-input-frame.png)

### 2. Clay room with two mannequins and a scale
![Clay room](img/2-clay-room.png)

### 3. Frame pixels on back wall and fireplace; rough colours on the mannequins
![Textured room](img/3-textured-room.png)

### 4. Gaps in pictures and fireplace filled (mirroring and simple inpainting, guessed)
![Filled gaps](img/4-filled-gaps.png)

### 5. Filled pieces placed back in the room
![Room with filled gaps](img/5-room-filled.png)

### 6. Future step: estimated view from behind the man (hand-drawn)
![Over the shoulder](img/6-over-shoulder.png)

Steps 4 to 6 show the aim. No generative model was used; the centre picture shows that simple filling cannot invent missing content.

## Processing order (per frame, proposed)
| Step | What | Milestone |
|---|---|---|
| A | Read the frame | M4 |
| B | Segment every object, static and moving, one mask each | masks M3/M4, separate objects M7 |
| C | Depth and room fitting, using only unobstructed wall and floor | M4 to M6 |
| D | Texture seen pixels, each object and wall separately | M7 |
| E | Guess what was never seen: the whole wall behind each object, and each object's hidden parts and backside | M7, M8 |
| F | Hide, move or replace | M8 |

Gaps are filled in step E, before the user touches anything, so hiding or moving only reveals what is already there. Shadows and light changes would still need updating (M9).

### 7. Segmented objects
![Segmented objects](img/7-segmented.png)

### 8. Independent objects (hatched = guessed)
![Independent objects](img/8-independent.png)

### 9. People and centre picture hidden (dashed = revealed area)
![Hidden objects](img/9-hidden.png)

### 10. Fireplace, poster and people moved
![Moved objects](img/10-moved.png)

Hand-made mock-ups: masks outlined by hand, walls behind objects plain colour, object backsides not modelled.

## Verify and correct (proposed, with M10)
Every guess is temporary. Frames, masks and user edits are stored from the start (M5), and the scene is rebuilt from them.

1. Find the new frame's camera from fixed points (corners, mantel). Skip frames that cannot be placed reliably.
2. Render the current scene from that camera.
3. Compare with the real frame: outlines, colours, depth.
4. Update only the affected objects and keep an undo entry.

| Conflict | Result |
|---|---|
| Frame vs guess | Frame wins if the view is clear; an unclear view only lowers confidence |
| User correction vs frame | Ask the user |
| Frame vs frame | Check for movement or changed light; if unclear, ask |

### Example: the lamp is part of the picture (hypothetical, hand-made)
![Current guess](img/11-lamp-guess.png)

![Simulated later frame](img/12-later-frame.png)

The two masks are merged, the lamp object is removed, newly seen pixels replace guesses, the rest between is guessed again, and the wall behind is updated.

![Merged picture](img/13-merged.png)

## Decided by the owner
- Separate app, reusing the hmmly-* core libraries.
- Input: one single frame.
- Rust only. hmmly-ml and hmmly-media crates must be used where possible; missing functionality is added to those libraries.
- Backend on vast.ai. 32 GB GPU available to rent, smaller preferred. No real time needed.
- First prototype: room shell only (straight walls, windows, doors) in plain clay colour. No static or moving objects.
- Room dimension learning is its own milestone.
- The app works from a plain image or video. No extra sensors, professional equipment or measured data.

## Milestones (in order; numbering and order proposed)
| No. | Name | Content | Done when |
|---|---|---|---|
| M1 | Setup and approval | Gate (rg): new `backlot` repo, place in the queue, engine move | Gate has decided |
| M2 | Feasibility test | 3 frames of one room with known dimensions, no app code; compare depth only, LLM only and both (hybrid). Known dimensions only grade the test; the app never gets them | Wall length error and found doors/windows meet limits set beforehand |
| M3 | Vision engine in hmmly-ml | Move fsd-17 `crates/nn` to hmmly-ml; run the segmentation network | Depth and segmentation run from hmmly-ml |
| M4 | Clay room | Upload frame, walls/doors/windows in clay, orbit/pan/zoom | A test frame gives a viewable room |
| M5 | Room correction | Drag or rotate walls, save frame, masks, suggestion and final walls | Corrections are stored |
| M6 | Room dimension learning | Small network trains on corrections in the background | Beats the uncorrected suggestion on held-out rooms |
| M7 | Wall texturing | Separate objects from walls, then movie pixels onto walls, floor, ceiling, doors, windows; a generative model estimates hidden and unseen parts | To be defined |
| M8 | Objects | Segment objects, make each a 3D model, texture it from movie pixels plus estimated pixels, hide or replace | To be defined |
| M9 | Lights and shadows | Generated lighting | To be defined |
| M10 | Video input | A movie clip instead of one frame; verify and correct earlier guesses | To be defined |

## Pipeline for M2 to M4 (not tested)
| Step | What | Source |
|---|---|---|
| 1 | Decode picture, resize | hmmly-image |
| 2 | Metric depth | Depth Anything V2 indoor (in fsd-17) |
| 3 | Label wall, floor, ceiling, door, window | ADE20K segmentation network (new) |
| 4 | Fit floor, ceiling, walls at right angles; extend behind objects; close the room | new, plain geometry |
| 5 | Doors and windows as rectangles on the wall planes | new, plain geometry |
| 6 | Clay render, orbit / pan / zoom | fsd-17 WebGPU renderer; pan to add |

No generative model for images or 3D is needed up to M6.

## Hybrid estimation (LLM + geometry)
| Task | Done by |
|---|---|
| Name walls, mantel, posters | LLM and segmentation |
| Scale clues (mantel, person, door height) | LLM |
| Position of walls and camera | Depth and plane fitting, then user correction |
| Unseen layout, window, door, period style | LLM, tagged as guessed |
| Same corner across shots | LLM proposes, geometry checks |

- The multimodal LLM (e.g. Claude) does not measure alone: its coordinate outputs are approximate.
- Claude does not generate images; textures and 3D models for missing objects need a separate generator (in hmmly-ml, later).
- Frames would leave the server for an outside API.

## Surface tags
| Tag | Source |
|---|---|
| Seen | movie pixels |
| Corrected | set by the user |
| Guessed | LLM or generator |

The room improves as more frames arrive: movie pixels replace guesses, never the other way round.

Generated people stay dressed as in the film.

## Notes
- Texturing: fsd-17 already colours its surfaces with camera pixels; reusing that on flat walls and 3D object models still has to be built (not tested).
- Libraries: changes are made by the library agents, not the app. hmmly-ml currently has transformer and audio models only; M6 training would be added there.
- Licence: NVIDIA SegFormer ADE20K weights are non-commercial, avoid. This may also concern the Cityscapes SegFormer in fsd-17 (not checked). Candidate: openmmlab/upernet-convnext-tiny (listed as MIT). ADE20K images are research-only; what that means for trained weights is unsettled.
- Limits: one picture does not show the whole room, so unseen walls are assumed; fully hidden doors or windows are not invented.
- M6: the big depth model stays unchanged. Walls moved by eye are only estimates. Keep measured rooms out of training. Likely needs hundreds of rooms or more to generalize (estimate, not tested); computer-generated rooms could give a head start.
- Queue: fsd-17 work is queued after fahrstuhlmusik and owner tests; whether that applies to Backlot is for the gate.

## Sources per step
Checked on 26 Dec 2026 from search excerpts and abstracts, not full papers. These are arXiv papers; peer review was not checked for each. None has been tested in Backlot, and licences were not checked.

| Step | Source | What it backs |
|---|---|---|
| Whole idea | [Film2World](https://arxiv.org/abs/2612.16144) | A shared 3D world from multi-shot film clips; closest to the goal |
| Whole idea | [MAVE](https://arxiv.org/abs/2611.22464) | Editable 3D blockouts from film shots |
| B Segmentation | [SAM 2](https://arxiv.org/abs/2408.00714) | Promptable masks in images and video |
| C Depth | [Depth Anything V2](https://arxiv.org/abs/2406.09414) | Depth from one picture, with metric versions |
| C Walls | [PlaneRCNN](https://arxiv.org/abs/1812.04072), [Render-and-Compare room layout](https://arxiv.org/abs/2001.02149) | Planes and room layout from one view |
| C LLM estimates | [Thinking in Space](https://arxiv.org/abs/2412.14171), [ReVSI](https://arxiv.org/abs/2604.24300) | Multimodal LLM spatial skill was below human level; the benchmark itself has been questioned |
| M5 Correction | [Human-in-the-loop layout corrections](https://arxiv.org/abs/2503.11806) | User marks local errors, a model fixes them |
| M6 Scale | [Test-time adaptation for metric depth](https://arxiv.org/abs/2412.14103) | Depth can be rescaled from a few points without fine-tuning; in Backlot they would have to come from the video itself |
| D, E Texture | [SceneTex](https://arxiv.org/abs/2311.17261) | Generated textures for indoor scenes |
| E Fill gaps | [LaMa](https://arxiv.org/abs/2109.07161) | Filling large holes in images |
| E Hidden object parts | [Amodal3R](https://arxiv.org/abs/2503.13439), [SAM 3D](https://arxiv.org/abs/2511.16624) | 3D objects from partly hidden views |
| E Back of people | [SiTH](https://arxiv.org/abs/2311.15855) | Guesses the back view of a clothed person |
| E Whole pipeline | [3D-RE-GEN](https://arxiv.org/abs/2512.17459) | One image to separate textured objects and background |
| F Hide or move | [GeoRemover](https://arxiv.org/abs/2509.18538) | Removing objects with their shadows and reflections |
| M9 Lights | [Editable indoor lighting](https://arxiv.org/abs/2211.03928) | Editable light estimate from one picture |
| M10 Camera | [MegaSaM](https://arxiv.org/abs/2412.04463), [ORBIT++](https://arxiv.org/abs/2608.22039) | Camera tracking in dynamic video, and how often methods fail |
| M10 Across shots | [3D humans and environments in TV shows](https://arxiv.org/abs/2207.14279) | Combining many shots of one set |
| Verify and correct | [ConceptGraphs](https://arxiv.org/abs/2309.16650), [VERA-3D](https://arxiv.org/abs/2612.19952) | Merging object records; when to revise them |

Open: no source was searched for projecting seen pixels onto surfaces (step D), and the conflict rules and surface tags are our own design. Scale comes from things visible in the picture (door height, mantel, people), so it stays an estimate; M5 corrections by eye are optional.
