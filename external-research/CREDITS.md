# Credits & Attribution

This project is a reverse-engineering and modding effort built on the public
research, tools, and creative work of many people who came before us. None of
this would be possible without them. We list every source, tool, and prior
work we have drawn on below — by name or handle, as accurately as we could
verify it — including those that helped only as inspiration.

## The original game

Enslaved: Odyssey to the West (2010; Premium Edition PC port 2013) is the
creative work of its developer and publisher. We are only modding it; we did
not make it, and all rights to the game and its assets belong to their
owners. **No game files, code, or assets are distributed in any of this
project's repositories.**

| Work | Creator(s) | Note |
|---|---|---|
| `UnrealEngineSDKGenerator` — the fork that actually ships **working** UE3 `GNames`/`GObjects` byte signatures, for UT3, APB: Reloaded, Tribes: Ascend and Hawken (plus BL2 and Rocket League); the source of the convergent `8B 0D ?? ?? ?? ?? 83 3C 81 00` pattern and the `FNameEntry` layout (2026-09-07) | KN4CK3R (original), polivilas (fork) | https://github.com/polivilas/UnrealEngineSDKGenerator |
| `bl-sdk/unrealsdk` — independent UE3 `GNames` signatures (Borderlands 1/2), the Borderlands address pair used for the adjacency figure, and the `ProcessEvent`/`CallFunction` **prologue-signature + detour** approach that needs no vtable index (2026-09-07) | apple1417 | https://github.com/bl-sdk/unrealsdk |
| The original UE3 SDK Generator, ancestor of this whole family, and its Cheat Engine Lua dumper port (2026-09-07) | TheFeckless | — |
| `RLSDK-Generator` — the Rocket League `GNames`/`GObjects` offsets used as the second adjacency data point, and `ProcessEventIndex = 67` (2026-09-07) | matix2 | https://github.com/matix2/RLSDK-Generator |
| `Unreal-Library` — its `GameBuild` table of ~25 UE3 titles' package/licensee versions, and the route to read Enslaved's own version out of an `NTEngine.u` header (2026-09-07) | EliotVU | https://github.com/EliotVU/Unreal-Library |
| `UPKUtils` — the companion tool for reading UE3 package headers (2026-09-07) | wghost | https://github.com/wghost/UPKUtils |
| `GSpots`, `UE-Dumper`, Unreal Finder Tool and UE4-Function-Address-Finder — checked 2026-09-07 and **ruled out as UE4/UE5-only**; credited for saving the next session the same check | Do0ks; McDaived; kovidomi and CorrM (crediting KN4CK3R and harakirinox); patrickBakin | — |
| Enslaved: Odyssey to the West, original game | Ninja Theory (developer); BANDAI NAMCO (publisher) | Built on Unreal Engine 3 with Ninja Theory's custom engine layer. |
| Premium Edition PC port (2013) | QLOC (port work, as commonly credited); BANDAI NAMCO | The version this project targets. |
| Unreal Engine 3 (the base engine) | Epic Games | The foundation Ninja Theory built on. |

## Tools, frameworks, and prior research this repo draws on

| Source / Work | Creator(s) | Link |
|---|---|---|
| REFramework / UEVR (D3D VR-injection methodology and reference) | praydog | https://github.com/praydog |
| MinHook (function-hooking library) | Tsuda Kageyu (TsudaKageyu) and contributors | https://github.com/TsudaKageyu/minhook |
| R.E.A.L. VR mods (alternate-eye D3D injection approach, inspiration) | Luke Ross | https://www.patreon.com/realvr |
| Vireio Perception (open-source D3D9 stereo injection, prior art for the D3D9 route) | Cybereality and the Vireio contributors | https://github.com/OpenVR-Advanced-Settings/Vireio-Perception |
| Helix Mod (D3D9 stereo shader-hacking methodology, inspiration) | Helix and the 3D Vision modding community | https://helixmod.blogspot.com |
| vorpX (proof that UE3/D3D9 titles can render stereo, inspiration) | Ralf Ostertag | https://www.vorpx.com |
| x64dbg (debugger) | Duncan Ogilvie (mrexodia) and contributors | https://x64dbg.com |
| Ghidra (static analysis) | NSA Research | https://ghidra-sre.org |
| OpenVR / SteamVR and OpenXR (VR runtimes) | Valve; The Khronos Group | https://github.com/ValveSoftware/openvr |
| UE3 community documentation (INI/console/cvar knowledge) | Epic Games and the wider UE3 modding community | https://docs.unrealengine.com |
| NVIDIA 3D Vision / UE3 stereo announcement (background research) | NVIDIA | https://www.nvidia.com |
| Epic Developer Community Forums (UE3 3D Vision failure-mode research) | Epic Games forum community | https://forums.unrealengine.com |
| PCGamingWiki (game-specific config/fix research) | PCGamingWiki contributors | https://www.pcgamingwiki.com |
| FearLess Revolution / CheatHappens / Plitch / GameCopyWorld (trainer prior-art research) | Respective site communities | https://fearlessrevolution.com |
| 3d-fixes (checked for UE3 stereo prior art) | DarkStarSword | https://github.com/DarkStarSword/3d-fixes |
| "Surface Sharing Between Windows Graphics APIs" and the `D3DPOOL` reference | Microsoft Learn | https://learn.microsoft.com/en-us/windows/win32/direct3darticles/surface-sharing-between-windows-graphics-apis |
| Special K wiki (D3D9 wrapper compatibility notes; not readable by automated fetch this pass) | Kaldaien and the Special K community | https://wiki.special-k.info/ |
| 3D Vision fix for ENSLAVED (the effects that break in stereo; the motion-blur requirement) — studied, nothing copied | eqzitara, via the Helix Mod blog | https://helixmod.blogspot.com/2013/10/enslaved-odyssey-to-west.html |
| vorpX community profile and reports for this game | vorpX forum community | https://www.vorpx.com/forums/topic/enslaved-odyssey-to-the-west/ |
| UDK/UE3 world-unit scale discussions (1 UU = 1-2 cm, the 96-UU character, the licensee variation) | Polycount community | https://polycount.com/discussion/74537/udk-player-scale |
| Community config findings: `MonkeyChaseCamera.ini` / `useAutoTiltup`, `FOVAngle`, `FOV` key bindings | Steam Community discussion participants | https://steamcommunity.com/app/245280/discussions/0/3829691612498924840/ |
| Microsoft Direct3D 9 reference — `D3DPOOL` (the 9-vs-9Ex differences box, DEFAULT lockability, pool×usage tables) and "Lost Devices (Direct3D 9)" (a 9Ex device never returns `D3DERR_DEVICELOST`) | Microsoft | https://learn.microsoft.com/en-us/windows/win32/direct3d9/d3dpool |
| dxwrapper — the `D3d9to9Ex` conversion, its `D3DPOOL_MANAGED → DEFAULT + D3DUSAGE_DYNAMIC` strategy and the compatibility limits it reports (studied, nothing copied) | elishacloud | https://github.com/elishacloud/dxwrapper |
| DirectX-Wrappers (the D3D9 interface wrapper headers the above builds on; studied, nothing copied) | elishacloud | https://github.com/elishacloud/DirectX-Wrappers |
| DxWnd discussion "d3d9 Device::Reset troubles!" — the observation that `BeginStateBlock` restores the device's COM method pointers and the re-hook fix | gho (DxWnd author) | https://sourceforge.net/p/dxwnd/discussion/general/thread/9b1c8171/ |
| "Hooking D3Device8 by replacing the VTable fails" — the same state-block table reset described on D3D8 | Paul Roussin, via the Microsoft DirectX graphics newsgroup archive | https://microsoft.public.win32.programmer.directx.graphics.narkive.com/PbJcO31s/hooking-d3device8-by-replacing-the-vtable-fails-info-needed |
| Enslaved PC debug menu (2020) and PS3 debug menu / debug camera (2017) — proof the shipped builds keep their debug systems (facts only; nothing downloaded) | dron_3 | https://dron-3.blogspot.com/2020/11/enslaved-odyssey-to-west-pc-debug-menu.html |
| Public Unreal Engine 3 source mirror — `GameCheatManager.uc`, `PlayerController.uc`, `GameInfo.uc`, `UnPlayer.cpp`, `UnIn.cpp` (exec dispatch order, cheat-manager creation; read online, nothing copied) | Epic Games; mirror by CodeRedModding | https://github.com/CodeRedModding/UnrealEngine3 |
| UDK `DebugCameraController.uc` (activation comment: Alt+C / both analogs) | Epic Games; mirror by snorrewb | https://github.com/snorrewb/IMT3601/blob/master/UDK/Development/Src/GameFramework/Classes/DebugCameraController.uc |
| UE3SDKGenerator — the `GObjects`/`GNames`/`ProcessEvent` recipe for calling UnrealScript from inside a UE3 process (MIT; studied, nothing copied) | ItsBranK, after TheFeckless | https://github.com/ItsBranK/UE3SDKGenerator |
| CodeRed Generator — modern UE3 SDK generator in the same lineage (MIT; studied, nothing copied) | CodeRedModding | https://github.com/CodeRedModding/CodeRed-Generator/ |
| Enslaved 2013 manual PLP instructions — the `[MonkeyGame.MKInput]` FOV key-binding recipe | imusrt, via WSGF | https://www.wsgf.org/blog/imusrt/2015/04/18/enslaved-odyssey-west-2013-manual-plp-instructions |

(Matches the credit list already established in `enslaved-vr-engine-research`
as of this repo's creation — kept in sync going forward.)

Development on this project is AI-assisted: much of the research, code, and
documentation was produced with **Claude (Anthropic)** (https://claude.com)
working alongside the project owner.

## Missing from this list?

If you — or someone whose work you know — contributed to, influenced, or
even just inspired anything used in this project and you aren't credited
here, please **open a GitHub issue on this repo** and we'll correct it as
soon as possible. We would much rather over-credit than leave anyone out.

## Respecting creators

This project exists because other people generously shared their
reverse-engineering research, tools, and modding know-how in public — we've
tried to credit every one of them by name or handle above, as accurately as
we could verify. If you are the creator or rightful owner of anything
credited or used here and you'd rather your work not be referenced in this
repo, or you want specific content removed or no longer used by the mod,
please tell us: **open a GitHub issue on this repo**. We'll act on that
request promptly — no argument, no delay — and we'll find another way to get
the job done that doesn't rely on your material. This is your work; we're
just grateful to have learned from it.

| DxWnd forum (SourceForge), Enslaved windowing threads | DxWnd community, user "gho" | https://sourceforge.net/p/dxwnd/discussion/general/thread/ebb1ab40/ |
| Steam Community discussions, app 245280 (windowed mode threads) | Steam users | https://steamcommunity.com/app/245280/discussions/ |
| BL1GOTYVR, `docs/HOOK_RESEARCH.md` (camera and stereo-boundary notes) | Mastersellz | https://github.com/Mastersellz/BL1GOTYVR |

## Sources (2026-12-23)

- **univrsal**, ue3-vr (README, releases, `meta/docs/enslaved-engine-map.md`, `meta/docs/04-recommended-architecture.md`, `meta/docs/09-stereo-artifacts.md`), read online: https://github.com/univrsal/ue3-vr
