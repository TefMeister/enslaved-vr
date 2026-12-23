# univrsal's ue3-vr plays Enslaved in VR on Direct3D 9, with DXVK handing the pictures to OpenXR

**Status:** 🆕 new · **Priority:** high. It answers the question the board's ⭐⭐ row asks ("re-plan the stereo work for
D3D10") with a different road, and it is somebody else's Enslaved VR mod, so the watch rule applies.

Read online on 2026-12-23: README, releases, the engine map and design notes under `meta/docs/`. Nothing downloaded,
nothing copied. All `[reported 2026-12-23]` unless tagged otherwise.

## What it is

- **ue3-vr** by univrsal: <https://github.com/univrsal/ue3-vr>, zlib licence, created 2026-11-26. It began as a Remember Me mod;
  **v0.4.0 (2026-12-05) added Enslaved**, listed as playable, tested by its author on small parts of the game.
- Both eyes with head tracking at the headset's resolution, the HUD on a panel, the VR controllers acting as the pad, a
  settings menu worked with a laser, a free camera. No tracked hands or body.

## How it gets the pictures out, and why that matters here

Our road so far: a shared picture needs a Direct3D 9**Ex** device; the game makes a plain one; upgrading it means
rewriting every MANAGED memory request (dossier, around "D3DPOOL_MANAGED does not exist on a D3D9Ex device"). Tefa turned
that down on 2026-09-29 and chose the game's Direct3D 10 mode, which then would not open in a window.

ue3-vr leaves the game on plain Direct3D 9 and puts **DXVK** underneath it. DXVK runs Direct3D 9 on Vulkan and offers a
way to reach its Vulkan device and images, so the mod gives those straight to OpenXR's Vulkan side. **No Ex device, no
memory rewrite, no shared handles, no Direct3D 10.** `[reported; not tried by us]`

**Both eyes in one frame:** it does not draw the game twice. It adds a second view to the frame's own view family (the
road the cross-engine Unreal 3 page already recommends since 2026-09-23), and gives each eye its own view state so that
effects which remember the last frame do not mix the eyes.

## Its engine map for the Steam build

For the program with build stamp `0x52b0847e`, base `0x00400000` (`meta/docs/enslaved-engine-map.md`). **Check the stamp
against ours before using any of it.**

| What | Where |
|---|---|
| CalcSceneView | `0x00984AB0` (5 arguments, `ret 0x14`); the per-frame call returns to `0x00988412` |
| GetPlayerViewPoint / GetFOVAngle thunks | `0x005D7930` / `0x0096B0A0` |
| FPerspectiveMatrix | `0x0096A370` (4 arguments) |
| AllocateViewState | `0x00C84330` |
| GNames / GObjects | `0x0242B954` / `0x0242B984` |
| near plane | `0x02312DFC` (10.0) |
| viewport resize | `0x0158A430` |
| motion blur switch (`bAllowMotionBlur`) | `0x02434474` |
| LocalPlayer | view state `+0x84`, origin `+0x64`, size `+0x6C`, actor `+0x3C` |
| camera cache point of view | `+0x364` |

Two of its facts agree with ours, found separately: `UObject::Class` at `+0x30` and ProcessEvent as entry 64 (`+0x100`).
That is a fair sign the map describes our build `[hypothesis]`.

## What goes wrong with two views, from its fault log

Written for Remember Me (`meta/docs/09-stereo-artifacts.md`), same engine family; a checklist for ours:

- **An effect cut into horizontal bands, right eye only:** a shader constant turns the pixel's position into screen space
  with the size of one eye but not its **offset** in the shared picture, so the right eye reads the last column. Their fix
  spots that constant when it is set and adds the offset. (The constant itself is that studio's own; the fault is general.)
- **Smoke cut off and fog with a hard edge, right eye only:** the copy of the scene colour made per view took the wrong
  region of the picture.
- **Character shadows shifted opposite ways in the two eyes** when the eyes' fields of view are lopsided: still open there.
- **Menus and loading screens** are shown as one flat panel, not in 3D.
- **For testing without a headset:** both eyes drawn flat side by side with the headset's real lopsided field of view typed
  in, then captured with RenderDoc, which crashes while the OpenXR side is running.

Known faults in Enslaved itself: a highlight effect differs between the eyes, HUD text has a fixed pixel size, and the
render scale is read only at the start.

## Next step it unlocks

1. **Tefa's decision** (watch rule): keep ours going or pause. Ours aims at more than theirs (hands, body).
2. **If ours goes on:** before any Direct3D 10 work, one cheap test of the new road: does Enslaved reach its menu with a
   plain DXVK `d3d9.dll` beside our proxy? That needs one flat launch and nothing of ours changed.
3. **Zero code is taken from it.** The licence is friendly, but our rule is to credit and write our own.
