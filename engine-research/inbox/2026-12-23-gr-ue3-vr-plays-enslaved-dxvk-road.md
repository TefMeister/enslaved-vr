# /gr → modding lane: a public Enslaved VR mod keeps Direct3D 9 and lets DXVK feed OpenXR (answers the D3D9Ex dead end)

**From:** /gr check-in, 2026-12-23. **Dossier section:** the shared-picture dead end ("it requires a D3D9Ex device, and
Enslaved does not create one" / "`D3DPOOL_MANAGED` does not exist on a D3D9Ex device"). **Board row:** ⭐⭐ "then re-plan the
stereo work for D3D10".

**univrsal's ue3-vr**, <https://github.com/univrsal/ue3-vr>, plays Enslaved in VR since v0.4.0 (2026-12-05) `[reported 2026-12-23]`. The game stays on
plain Direct3D 9; DXVK sits underneath and its Vulkan images go straight to OpenXR. No Ex device, no MANAGED rewrite, no
Direct3D 10. Both eyes come from two views in one frame. It also publishes an address map for the Steam build (stamp
`0x52b0847e`); two of its facts match ours.

**Suggested changes:**
1. `claude-memory/WATCHING.md`: a row for `enslaved-vr` (this lane may only read that file).
2. Board: one question for Tefa, keep ours going or pause. Nothing is paused by this drop.
3. If it goes on: put a one-launch test (plain DXVK under our proxy, does it reach the menu?) **before** the Direct3D 10
   re-plan, and check our program's build stamp against theirs before using any address.

Topic: `external-research/topics/2026-12-23-ue3-vr-plays-enslaved-on-direct3d-9-through-dxvk.md`.
