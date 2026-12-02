# Changelog

All changes made by the AdiBags Forever port, relative to upstream AdiBags
(<https://github.com/AdiAddons/AdiBags>, commit `10808e8`, v1.10.29).
Dates are in ISO format.

## Unreleased

### 2026-12-02

- Imported the full upstream AdiBags history as the base of the port.
- Added `AdiBags_Forever.toc` and `AdiBags_Config_Forever.toc` (`## Interface: 16001`, title "AdiBags Forever"). Removed the Retail, Vanilla, TBC, Wrath and Cata TOC files.
- Removed the upstream deprecation popup.
- Added an English README with credits, installation guide and known limitations.
- Detect WoW: Forever (`WOW_PROJECT_CAMELOT`) and use the retail code paths there.
- Build bag and bank IDs from `Enum.BagIndex`; no reagent bank and no Warband bank on Forever.
- Gear set filter: use `EquipmentManager_GetLocationData` where `EquipmentManager_UnpackLocation` is gone.
- Skip reagent bank buttons, events and sort hooks the client does not have.
- Keep the bank in Blizzard's window until bank tabs are supported (superseded by the bank tab support below).
- Options item lists: use `C_Item.PickupItem`.
- Bank: show the Forever character bank tabs (bag IDs 6 to 14) in the AdiBags bank window again; sort with `C_Container.SortBank`.
- Bank: the bag panel shows the sockets of tabs 2 to 9 and a purchase button based on Blizzard's `BankPanelPurchaseButtonScriptTemplate`; it opens automatically while no tab is purchased.
- Bank Switcher: pass the bank type to `UseContainerItem`, so items move into the bank.
- Added the strings "Bank tabs" and the tab purchase hint (English, German).

### 2026-12-02 (project stopped)

- Project stopped: not published, not maintained. README marks the repository as archived; the bug report form link is removed.

### Upstream issue fixes (2026-12-02)

- Item links: parse links that start with the new quality color code (`|cnIQ4:`) correctly (upstream #1024).
- Battle pets: read the species ID right after `battlepet:`, so caged pets no longer raise a `GetPetInfoBySpeciesID` error (upstream #1025, #1026).
- Masque: register the group callback with `RegisterCallback`; Masque 11.2.6 turned `SetCallback` into a no-op (upstream #1029).
- Trade goods split by expansion: fall back to the client's expansion name for expansions missing from the list (e.g. Midnight) instead of raising a Lua error.
- Renamed the TOC files to `AdiBags_Camelot.toc` and `AdiBags_Config_Camelot.toc`. The Forever client loads `_Camelot` TOC files, and the BigWigs packager detects Forever builds only by this suffix.
- Release packaging: `.pkgmeta` uses `CHANGELOG.md` as the release notes; GitHub workflows package every pushed tag with the BigWigs packager (upload to CurseForge when the project ID and API token are configured) and check the packaging of every push to main without uploading.
- Fixed load errors found in the first in-game test: the reagent bank update table and the "Deposit reagents" option are only built where the reagent bank exists, and the item category options skip item classes the client does not have (no glyphs on Forever).
- Item overlays read the item quality through the `C_Container.GetContainerItemInfo` wrapper; the old code read the 4th return value, which is a table field on Forever.
- `/adibags` enables the bundled options addon `AdiBags_Config` for the character when the client reports it as disabled, then loads it.
- Item level: no level number on arrows and bullets; it overlapped the quiver tag ("Kö").
- Equipment filter: arrows, bullets and quivers go to an own "Ammunition" section instead of a second "Miscellaneous" section.
- Equipment filter: quivers and ammo pouches, which the client reports as bags, also go to the "Ammunition" section.
- Options window title reads "AdiBags Forever <version>".
- Issue forms: the bug report form asks for the AdiBags Forever version, the area (bags, bank, options) and the BugSack error text; the upstream maintainer is no longer auto-assigned. README and release texts note that the bank tab support is not tested in game yet and link the issue tracker and a bug report form for players without a GitHub account.
