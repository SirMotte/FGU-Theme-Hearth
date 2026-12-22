# Sir Motte's Magnificent Darkness - Hearth Edition

Current Version: 2.9.65 - Torchbearer  
Release Date: December 22, 2026 - [Latest Changelog](https://www.fantasygrounds.com/forums/showthread.php?58034-Theme-SirMottes-Magnificent-Darkness&p=705296#post705296)

Original author: Sir Motte  
Maintainer: Justin Freitas

This is a Theme Extension for the [Fantasy Grounds Virtual Tabletop](https://www.fantasygrounds.com/).

![Showcase](https://user-images.githubusercontent.com/82598692/214700861-9e55f3c0-1541-41c6-b1fc-d6bd61e0ec5f.png)

Please relay questions and issue reports to [JustinFreitas](https://www.fantasygrounds.com/forums/member.php?34294-JustinFreitas).
You can still contact Sir_Motte, preferably on Discord, but he is, for now, no longer actively involved.

## Supported Rulesets (to varying degrees)

- Dungeons & Dragons 5E
- Dungeons & Dragons Classic / AD&D / 2E
- Dungeons & Dragons 3.5E
- Dungeons & Dragons 4E
- Pathfinder 1E
- Pathfinder 2E (and Legacy)
- Starfinder (SFRPG)
- Old School Essentials (Official & OSE2)
- Swords & Wizardry
- Daggerheart
- Call of Cthulhu 7E
- Mongoose Traveller 2E
- Cyberpunk RED
- Index Card RPG (ICRPG)
- XCore
- Cypher System
- Other Rulesets might work surprisingly well, please test them and possibly report your findings.

## Special Contributors

- [MeAndUnique](https://github.com/MeAndUnique)
- [Saagael](https://github.com/Gtaray)
- [JustinFreitas](https://forge.fantasygrounds.com/crafter/60/view-profile) - Current Maintainer
- [bmos](https://github.com/bmos)
- [Zarestia](https://github.com/ZarestiaDev)
- Unofficial Developers Guild

## Foreword

Developed to reduce eye strain during low-light use of FGU while aligning with established visual‑UI principles and the creator’s preferences, this theme emphasizes a clean, flat UI and strong readability.

## Features

- Reduced dark color palette
- 7:1 value contrast for readable text even at small font sizes
- Redesigned UI: no soft edges, 3D effects, or textures — simple, flat, and clean
- Fonts replaced with Roboto Sans
- Adjusted font sizes and colors for consistency and legibility
- Color‑coded action buttons for faster recognition
- Enhanced radial menu with additional unique icons (thanks to Saagael and MeAndUnique)
- Hotkey bar improvements: no distracting link icons (implemented by MeAndUnique)
  Note: previously placed hotkey links must be re-linked to remove existing icons

## Compatibility Information & Known Problems

This theme uses a high load order of 1500 so it can overwrite most extensions’ UI elements. Any extension that should override this theme must set its load order to 1501 or higher in its extension.xml

- Font extensions (e.g. by Mattekure) — may revert text color to black, making it hard to read.
- Console warnings — you may see [Warning] entries related to this theme; these are harmless and indicate an unsupported extension. [ERROR] entries are serious; please report any errors mentioning this theme.
- Chat Aesthetics Configurator (by Drowbe, maintained by rhagelstrom) — its font and chat color settings conflict with this theme. If you use it, set the configurator to default color in its settings.
- PFRPG2 ruleset — if used, restart both the client and the launcher after installing the theme; otherwise action icons may not display.

## Installation - Forge (Recommended)

1. Subscribe to the FG Forge item: <https://forge.fantasygrounds.com/shop/items/12/view> and update your Fantasy Grounds client.
2. On your campaign's Details page, enable the extension listed as **Theme: Hearth** in the **Extensions** section, then launch the campaign.
3. Done — enjoy the theme!

## Installation — Manual (GitHub)

1. Download the theme from GitHub: <https://github.com/SirMotte/FGU-Theme-Hearth/releases>
2. Move the file named `Theme_SirMotte_Hearth.ext` into the `Extensions` folder inside your Fantasy Grounds Data directory.
3. On your campaign's Details page, enable the extension listed as **Theme: Hearth** in the **Extensions** section, then launch the campaign.
4. Done — enjoy the theme!

## Customization Bonus Extension

- To customize your GM icon, download the GM Icon Replacer extension and follow its README: <https://github.com/SirMotte/FGU-GM-Icon-Replacer/blob/GM-Icon_Replacer-Main/README.md>.

Enjoy!
Sir Motte

## Changelog History

- 2.9.49 - Torchbearer - Frame adjustments, UI templates, and documentation sync.
- 2.9.50 - Torchbearer - Fix for Global Effects button in top bar of Combat Tracker.
- 2.9.51 - Torchbearer - Combat Tracker Global Effects header rework (safe full-width method). ICRPG and Cyberpunk Red font path fixes. Arcane Ward pactmagic pressed icon fix.
- 2.9.52 - Torchbearer - 5E Life Ledger extension compatibility for the Combat Tracker header column order (Init, HP, Tmp, Wnd/Cur) with Wnd/Cur HPDM toggle support. Added Mongoose Traveller 2E (MGT2) support with a Traveller-specific client CT header margin.
- 2.9.53 - Torchbearer - Image pane highlight color change.
- 2.9.54 - Torchbearer - Reverted the image pane color back to the 2.9.52 color since FGU is providing the fix for the highlight color in the layers pane.
- 2.9.55 - Torchbearer - MGT2 client CT header alignment refinement (END/STR/DEX labels and Name), host CT header repositioning with visibility icon aligned to row icons, and dead/dying NPC rows now hide the faction icon while the delete button shows so columns stay aligned (MGT2-only). Repo maintenance: ignore the local .claude/ tooling folder in git.
- 2.9.56 - Torchbearer - CoreRPG chat share button offset typo fix, safe hotkey drop hook chaining, immediate MGT2 Combat Tracker layout alignment upon startup, and cross-platform Python build script.
- 2.9.57 - Torchbearer - Modernize against latest FGU CoreRPG (v4.8+) and official rulesets; prune retired FGC base templates and radial menusettings; fix 2E ability score dark text, alternating row colors, Kit overlap, Attack Matrix contrast, and charsheet header clipping; OSE2 charsheet buffer; consolidate charsheet HP colors, fix LibraryData references, clean legacy assets, and fix frame slice bounds for FGU 5.1.14+ compatibility.
- 2.9.58 - Torchbearer - Add dedicated ruleset support for Old School Essentials (official ruleset), Daggerheart, Swords & Wizardry, and XCore; scope Cyberpunk RED ThemeManager and ICRPG graphics to their respective rulesets; fix OSE2 class_detail level_label visibility and npc_spells_detail_ct spelllevel control tag; add MGT2 spacecraft font overrides and OSE/OSE2 Giant language font; recolor sidebar expand/collapse arrows to #FFF0CA, restore CoreRPG dynamic active/disabled CT token decorator colors, windowtitlebar properties, and native Rest radial menu icons; add nil-safety guards across extension and multi-ruleset scripts; fix ConvertColors.ps1 syntax; prune 181 unreferenced assets (~1.89 MB) and 3 empty ruleset stubs.
- 2.9.59 - Torchbearer - Fix CoreRPG Combat Tracker NPC visibility and identification toggle buttons (merge="resetandadd"/"add" on <state> tags), add left-side toolbar anchor offsets on Reference List, Token Bag, and Story windows, remove white alternating row stripes in OSE, update 2E cta_skills_host <child> merge attributes, add merge="merge" to 5E npc_importantdeath_label, modernize Author extension masterindexitem override, and add static FGU XML validator to build.py and CI.
- 2.9.60 - Torchbearer - Add Hearth-styled dark button graphics for 2026 CoreRPG/5E Cast, Save, and Power Save action roll buttons (button_action_cast, button_action_save, button_action_powersave) and all 9 new CoreRPG 2026 effect cycler toggle states (1/R, 2/R, 1/T, T->S, S->T, End Next, Short Rest, Long Rest, Turn); remove obsolete label_ct template override.
- 2.9.61 - Torchbearer - Fix CoreRPG calendar DB handler leak, ActorHealthManager status color registration order, hotkey drop registration, dedicated search icon, radial_power_action_* icons, calendar bold/bold-italic TTFs, and FGU 5.1.14+ 9-slice/offset bounds; restore per-ruleset character sheet minimum dimensions and top menubar offsets; fix contrast, merge attributes, and super.onInit() chaining across AD&D 2E, 4E, 5E, 3.5E/PFRPG, OSE2, Cyberpunk RED, PFRPG2, MGT2, Daggerheart, CoC7E, and ICRPG; scope extension clobbers (including XCore fieldred), consolidate 7 duplicate TTF font pairs, prune 53 unreferenced assets, and expand build.py / Luacheck CI validation.
- 2.9.62 - Torchbearer - Overhaul all 8 CoreRPG Combat Tracker effect toggle pill icons (END, TURN, STRT, ENDN, RSTS, RSTL, SELF) with 1px gold/metallic bezels, crisp white pixel typography, and semantic color coding; add themed dark-mode icon for CoreRPG's new initiative-source toggle (button_toggle_source / SRC).
- 2.9.63 - Torchbearer - Add Hearth-styled Manual Rolls Faux Roll button (button_dialog_fauxroll / _down) and all 12 Daggerheart action roll icon pairs (dh_button_action_*); promote ct_subgroupbox globally (deduplicating 2E/5E/OSE/OSE2 and theming Savage Worlds Mass Battles); prune orphaned manualroll_entry frame and PNG.
- 2.9.64 - Torchbearer - Theme Advanced Story / Reference Manual Builder block-add buttons (button_ref_block_add_base + StoryManager.setBlockButtonIconColor) and add Hearth-styled button_add_story_advanced / _down icons; map fieldfocusplus to Hearth's warm-amber fieldfocus frame; fix 4E npc_trap_listitem merge target and modernize Author override to DB.* APIs.
- 2.9.65 - Torchbearer - Add Hearth-toned field_dice_empty icon (#FFF0CA, ~30% opacity) in graphics_icons.xml for legible empty dice placeholders over dark fields (FGU v5.1.16+ CoreRPG/OSE compatibility).

## Credits

A number of icons are derived from the [ByteDance Open Source Icon Library](https://iconpark.bytedance.com/official). They were heavily modified but provided a valuable starting point.
