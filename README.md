# AdiBags Forever

**Unofficial port of [AdiBags](https://github.com/AdiAddons/AdiBags) for World of Warcraft: Forever.**

AdiBags Forever shows the contents of your bags in a single window and sorts the items into sections with smart filters. It is the original AdiBags by Adirelle and its contributors, adapted to the WoW: Forever client (patch 1.60.x, `## Interface: 16001`).

> This is not an official AdiBags release. Please do not report problems with this port to the original AdiBags project. Use the issue tracker of this repository instead.

## Credits

- **AdiBags** was created by **Adirelle** and is maintained by the AdiBags contributors.
  Original repository: <https://github.com/AdiAddons/AdiBags>
- AdiBags Forever is based on upstream commit `10808e8` (version 1.10.29, 2024-09-07). The full upstream history is kept in this repository.
- All credit for the addon itself goes to the original authors. The port only adds the changes needed for WoW: Forever, listed in [CHANGELOG.md](CHANGELOG.md).

## What is different from AdiBags

- Loads on WoW: Forever only (`AdiBags_Camelot.toc`; `Camelot` is the internal game type name of Forever). The TOC files for Retail and the Classic flavours are removed.
- Detects the Forever client (`WOW_PROJECT_CAMELOT`) and uses the retail code paths.
- Supports the Forever bag layout: backpack, four bags and the reagent bag. Code for the reagent bank and the Warband bank, which Forever does not have, is switched off.
- Supports the Forever bank: the character bank tabs are shown in the AdiBags bank window. The bag panel of the bank shows the tab sockets (put a bag in or take it out) and a button that purchases the next tab.
- The upstream "this addon is deprecated" popup is removed.
- Fixes for known upstream issues (2026-12-02): item links with the new quality color prefix (#1024), caged battle pets (#1025, #1026), Masque skin changes (#1029) and trade goods from expansions missing from the expansion list.

Changes are dated in [CHANGELOG.md](CHANGELOG.md). Modification notice: this repository contains modified versions of the AdiBags source files, changed from 2026-12-02 on.

## Installation

1. Download the latest `AdiBags` zip file.
2. Close WoW: Forever.
3. Extract the zip into the Forever AddOns folder, so that you get `..._forever_/Interface/AddOns/AdiBags/` and `..._forever_/Interface/AddOns/AdiBags_Config/`.
4. Remove any other copy of AdiBags from that folder first.
5. Start the game and enable "AdiBags Forever" in the addon list.

The folder is named `AdiBags` on purpose: existing AdiBags plugins that declare `## Dependencies: AdiBags` keep working.

Configuration: `/adibags`, the Blizzard options panel, or right-click on an empty spot in the bag window (if enabled).

## Known limitations

- **Bank:** the bank tab support has not been tested in game yet. If something does not work at the bank, please [open an issue](https://github.com/DocCr0c/AdiBags-Forever/issues). Tab names, tab icons and the per-tab deposit settings of Blizzard's bank window are not shown.
- **Keyring:** the Forever keyring is not shown in the AdiBags window yet.
- **Settings:** during the Forever beta the client did not load saved addon settings after a restart. If your AdiBags settings reset on every login, that is a client issue, not an AdiBags one.
- The port has only been tested on WoW: Forever. Plugins written for AdiBags may need their own updates.

## Reporting bugs

Found a bug? Open a [GitHub issue](https://github.com/DocCr0c/AdiBags-Forever/issues), or use the [bug report form](https://docs.google.com/forms/d/e/1FAIpQLSewSHpIEYKKaTF8sMD3wg73Qafk19ojekD3dWjMPoQEAcBWvg/viewform) if you don't have a GitHub account. Install [BugGrabber](https://www.curseforge.com/wow/addons/bug-grabber) and [BugSack](https://www.curseforge.com/wow/addons/bugsack) and include the full error text in your report.

## License

AdiBags Forever is free software under the **GNU General Public License v3** (or later), like the original AdiBags. See [LICENSE](LICENSE). All original copyright notices are kept.
