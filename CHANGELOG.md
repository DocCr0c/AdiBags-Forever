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
- Keep the bank in Blizzard's window until bank tabs are supported.
- Options item lists: use `C_Item.PickupItem`.
