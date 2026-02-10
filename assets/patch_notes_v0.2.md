# Patch Notes v0.2 (2026-02-10)

## Summary
- UI Toolkit HUD stabilized for builds (runtime template loading + ResourceManager late-binding).
- Build menu + inspector UX adjustments (Town Hall title, inspector full height, close-only behavior).
- Manual click upgrades via Workshop building.
- Build menu filtering and ordering fixed; one-build-per-type handled at runtime only.
- Iso sorting improvements (TownHall sorting group, SortByRoot fix).

## UI Toolkit & Build Stability
- Added Resources fallback for UXML templates: `Resources/UI/ResourceSlot.uxml`, `Resources/UI/BuildCard.uxml`.
- `GameHUDController` now retries binding to `ResourceManager` (late init), rebuilding resource bar and enabling build buttons.
- Scene `IdleMain` uses manual `resourceTypes` list and disables `showOnlyUnlockedResources` to keep HUD visible in build.
- Permanent `EventSystem` + `InputSystemUIInputModule` added to scene; runtime creation removed from HUD controller.

## Build Menu & Inspector UX
- Inspector now stretches to bottom of screen.
- Build menu title added: “Town Hall” (top-left).
- Inspector closes only via X (TownHall click no longer toggles/close).
- Build menu shows only `ShowInBuildMenu` types and respects `OrderIndex`.
- One-build-per-type now hidden at runtime only (does not mutate asset on disk).

## Manual Click Upgrade (Workshop)
- Added `ManualClickSystem` singleton for global click amount.
- Added `ManualClickUpgrade` component to apply BuildingType upgrade levels to global click.
- `BuildingType.UpgradeLevel` now includes `manualClickAmount`.
- Inspector shows manual click upgrade preview and current value.

## Sorting / Rendering
- `IsoSortByY` added for Y-based sorting with collider-bottom option.
- TownHall uses `SortingGroup` with `SortByRoot` for correct overlap.
- Sorting debug tool added (temporary) for diagnostics.

## UI Interaction Rules
- Clickable nodes no longer blocked by UI.
- Building inspector does not open new building while already open.

## Number Formatting
- All UI + floating text values now format large numbers (K/M/B/T).

## Files Touched (high level)
- UI: `Assets/UI Toolkit/GameUI.uxml`, `Assets/UI Toolkit/GameHUD.uxml`, `Assets/UI Toolkit/GameHUD.uss`
- HUD logic: `Assets/Scripts/UI/GameHUDController.cs`
- Build system: `Assets/Scripts/BuildingSystem/GridBuildingSystem.cs`
- Manual click: `Assets/Scripts/Core/ManualClickSystem.cs`, `Assets/Scripts/Buildings/ManualClickUpgrade.cs`
- Sorting: `Assets/Scripts/BuildingSystem/IsoSortByY.cs`, `Assets/Scripts/Core/TownHallClick.cs`
- Formatting: `Assets/Scripts/Core/NumberFormatter.cs`
- Scene: `Assets/Scenes/IdleMain.unity`

## Notes / Cleanup Suggestions
- Remove `SortingDebugReport` from scene/build if no longer needed.
- Verify TownHall prefab uses SortingGroup (SortByRoot) in final prefab.
