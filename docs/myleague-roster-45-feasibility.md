# MyLeague 45-player roster capacity — feasibility investigation

**Requested target (confirmed 2026-12-19):**
- Starting Squad: 28
- Substitute: 16
- Reserve: 1
- Total distinct players: **45**

## Status

**Not implemented. No game/save file has been modified.** This branch records verified constraints and the evidence needed before attempting a native patch. Increasing only the Python/API limits would not increase the retail game's capacity and could create invalid saves or failed match starts.

## Verified limits in the current reference implementation

1. `gateway/work/tools/my_league.py`
   - The saved special squad is rejected when `len(player_list) > 40` (around line 212).
   - The authoritative saved START roster is rejected when `len(saved) > 40` (around line 281).
2. `gateway/work/tools/myleague_plan.py`
   - Source roster and START entries must each contain 11–40 items (around lines 55–57).
   - `match_plan_settings.order` must contain 11–40 items (around line 99).
3. `tools/extract_native_league_rosters.py`
   - The currently decoded native database extractor validates each club roster in the observed range 11–40. This is a database-roster observation, not proof that the match bench UI and career roster share one limit.
4. `docs/test6-myleague-investigation.md`
   - Records analysis of the native START producer and states that its produced player list is capped at 40. It explicitly describes the 40-player limit as consistent with the current protocol.

These independent checks mean the existing 40-item restriction is not just one UI input limit. The save-plan/API layer and the analyzed native START path both enforce or produce at most 40 entries.

## Available source-artifact audit

The GitHub `efootxi` repository tree contains no checked-in game `.apk`, `libUE4.so`, `.cpk`, `.bin`, `.ucas`, or `.utoc` binary from which to implement and verify a retail native patch.

The user's available Library/chat files include Android DEX files, a Python `app.imy` archive, `stdlib-arm64-v8a.imy`, one 60 MiB `pc1000_mobile_and.ucas`, and several `.utoc` files for other chunk names. The available set does **not** include the target game APK, `libUE4.so`, `dt200_mobile_all.cpk`, or `PlayerAssignment.bin`. The `.ucas`/partial `.utoc` assets are not a substitute for the native executable or a complete matching IoStore pair. Earlier DEX string checks found generic reserve-related strings but no verified 45-slot capacity implementation.

## Required investigation before a safe patch

- Obtain the exact retail APK/build matching the user's installed game and extract its ARM64 native library (especially `libUE4.so`) plus the matching resource/IoStore files.
- Trace all consumers/producers of the player-list count and the 40-entry `order` array, not only the server-side validation. Check serialization lengths, fixed-size arrays, bounds checks, UI bench rows, reserve storage, save/load migration, substitutions, and match-start construction.
- Determine whether the requested groups are separate native containers or partitions of one roster. The desired total is 45; do not assume the game can represent 45 simply by expanding the existing 40-slot plan.
- If the native data model can be extended safely, patch a copy only, with explicit schema/version handling and rollback. Preserve the original APK/save.
- Validate at minimum: 28+16+1 counts after save/reload; all 45 identities unique and owned; match-plan order and player references in bounds; 16 substitutes visible and selectable; 1 reserve retained; substitutions work; match starts and completes; old 40-player saves remain compatible.
- Require a real-device test on the exact game build before calling the feature working.

## Current conclusion

The 45-player target cannot be delivered safely from the currently available repository and files. The next technical blocker is the matching retail native executable and complete resource set—not more time spent changing the existing Python 40-player checks. Do not raise those checks to 45 until the native consumer path is proven to accept 45.
