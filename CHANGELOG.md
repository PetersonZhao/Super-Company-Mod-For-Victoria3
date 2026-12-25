# Super Company - Changelog

## Unreleased - A Loom for the Land

- The International Commercial Group's annual reclamation project now adds 200 arable land to the selected state, up from 100. This applies to both random and manual site selection.

## Unreleased - Hundred-Year Population Plan

- Replaced the International Commercial Group's automatic +100% birth rate bonus with a player choice at first prosperity. Each decade offers no bonus, +10% or +100% nationwide. A timeout gives no bonus for that decade.
- The plan continues independently of company prosperity and the research milestone. Reviews repeat every ten years without an end date, including in extended campaigns. Added Simplified Chinese and English text.

## Unreleased - Random project sites

- All seven annual proposals now show a randomly selected eligible state. Accepting it completes the project immediately. For mining and marine development, choosing the mineral or operation completes the project. Manual selection keeps its final review, and timeouts still postpone development.

## Unreleased - Military Industrial Complex bonuses

- While prosperous, the Military Industrial Complex grants +100% each to ship critical hit chance, damage to hull, ship armor and damage to crew. The critical hit bonus scales the base chance.
- The same prosperity bonus reduces unit morale loss and supply consumption by 50% each. It increases ship critical hit damage and maximum hit points by 100% each and ship accuracy by 50%.

## Unreleased - Company output bonuses

- Replaced 36 prosperity throughput bonuses across eight companies. Each of 51 goods receives one nationwide output bonus without a matching increase in inputs. Different producers of the same good share the bonus.
- Added the 31 percentage modifier types missing from the vanilla 1.15.3 scripts and their six-language tooltips. No other mod is required.
- The Global Construction Group adds 400% of staffed construction sectors’ base construction. The Tech Industrial Group adds 100% of staffed universities’ base innovation. These points refresh monthly using vanilla production methods and clear on disbandment. Existing efficiency and innovation modifiers remain in place.
- Merchant marine, transportation, gold, clippers and steamers have goods bonuses. These bonuses do not multiply infrastructure, minting or ship construction points.

## Unreleased - Automotive Technology Requirement

- Removed Global Automotive Industries' Combustion Engine requirement from both the unlock and establishment checks. Its existing level-5 founding-building requirement still applies. Updated the Chinese and English README.

## Version 2.0.1 - Victoria 3 1.15 Compatibility

- Added the International Commercial Group’s independent annual All-Season Seed Bank project. Select one fully owned, incorporated state and add every missing potential for wheat farms, livestock ranches, and coffee, cotton, dye, opium, silk, sugar, tea, tobacco, and banana plantations in one approval. States with all eleven potentials are excluded.
- The new `super_company_agriculture` chain includes four-state pagination, final eligibility checks, cancellation/timeouts, saved annual and pending records, and Chinese/English text. It preserves existing potentials, does not add land or completed buildings, and has its own annual opportunity alongside reclamation and fisheries.
- Added Ultra-Pure Copper (极纯紫铜), key `prestige_good_copper`, using the supplied copper icon, base good `copper`, and the standard 0.1 prestige bonus. The Global Mining Resources Group now offers five prestige goods, with matching inline icon registration and six-language localization.
- Added Copper Mines to the Global Mining Resources Group's core industries and level-5 founding requirements. Copper inherits the existing +200% mining-group throughput without a second building-specific bonus.
- Added copper as the annual mineral project's sixth choice, granting +50 copper-mine capacity in the selected state. Existing resource IDs 1-5 are preserved; copper uses 6. Updated company descriptions in all six supported languages and annual event text in Chinese/English.
- Updated metadata from `1.13.*` to `1.15.*` after static checks against local Victoria 3 1.15.0. Actual in-game validation is still pending.
- Replaced standalone Campbell Soup with vanilla Gourmet Groceries. The new Maslosoyuz Butter otherwise pushes groceries to four registered prestige variants.
- Replaced standalone Swiss Tools with vanilla Precision Tools. The new Fiskars Tools otherwise pushes tools to four variants when Cheat Menu Pro is enabled. Both companies retain their prestige-good counts and all prosperity bonuses.
- Removed the two retired definitions and inline icon registrations, then deleted the unused Campbell Soup and Victorinox DDS textures and all twelve corresponding localization entries.
- Removed the unnecessary corrupted `localization/languages.yml` override so the game uses its current language list.
- Added UTF-8 BOM to 24 existing script files that the previous game log flagged or that used the same encoding.
- Corrected the outdated literacy-base comparison in the bilingual README and documented that 1.13 / 1.14 saves cannot be migrated to 1.15 by this mod update.
- Added `COMPATIBILITY-1.15.md` with audit evidence, the remaining Cheat Menu Pro engine-variant conflict, and required in-game checks. Vanilla files and other mods are unchanged.

## Unreleased - Annual Marine Development

- Added the International Commercial Group's annual Tidal Ledger project: choose fishing wharves or whaling stations and permanently add 50 levels of the selected resource capacity in one state.
- State-list creation, pagination, selection, and final application require full ownership, incorporation, and `is_sea_adjacent = yes`, matching both vanilla building potentials. Eligible coastal states can receive capacity from zero; normal building technology requirements still apply.
- Added four-state pages, operation reselection, final confirmation, cancellation and timeout handling, and independent country-local annual records alongside reclamation.
- Added Simplified Chinese and English localization and documented all six annual projects and marine acceptance checks.

## Unreleased - Unused Prestige Text Icon Cleanup

- Removed five unused inline text icon registrations for Benz Automobiles, Benz Engines, Mauser Rifles, Marconi Radio, and Rum after their custom prestige-good definitions were retired.
- Retained all seventeen active custom prestige-good text icons and their existing textures. This removes four stale texture lookups recorded in the previous game log.
- Updated the prestige-good audit report to record the cleanup. Changes are confined to this mod; vanilla game files and stored artwork are preserved.

## Unreleased - Tech Prestige Radios Fix

- Changed the Tech Industrial Group's radio prestige good to vanilla `prestige_good_ferranti_radios`, preserving its vanilla name and icon and the company's three prestige goods.
- Removed the mod's standalone `prestige_good_marconi_radio` definition. The current mod combination has three registered prestige radio variants, matching the engine limit.
- Updated the Chinese and English company documentation. Changes are confined to this mod; vanilla game files are preserved.

## Unreleased - Arts Academy Employee Requirements

- Added -75% Arts Academy employee requirements to the Tech Industrial Group's prosperity bonuses, using the existing `bg_arts` building group.
- Added modifier display settings and Chinese/English localization, and updated the company effect tables.

## Unreleased - British Dyes Prestige Good

- Added `prestige_good_british_dyes`, based on `dye`, with the existing `british_dyes.dds` icon and the standard 0.1 prestige bonus.
- Replaced the Petrochemical Giant's German Aniline selection with British Dyes, preserving its four prestige goods and vanilla German Aniline elsewhere. The current mod combination has two prestige dye variants.
- Added the inline text icon, six-language localization, and Chinese/English documentation with a Science Museum source for the historical British dye industry.
- Changes are confined to this mod; vanilla game files are preserved.

## Unreleased - Commercial Prestige Rum Update

- Changed the International Commercial Group's rum prestige good to vanilla `prestige_good_bacardi_rum`, preserving its vanilla name and icon and the company's twelve prestige goods.
- Removed the mod's standalone `prestige_good_liquor_rum` definition and updated the Chinese and English company documentation.
- Changes are confined to this mod; vanilla game files are preserved.

## Unreleased - Automotive Prestige Automobiles Compatibility Fix

- Changed Global Automotive Industries' automobile prestige good to vanilla `prestige_good_ford_automobiles`, preserving its vanilla name and icon.
- Removed the mod's standalone `prestige_good_benz_automobiles` definition. Vanilla's two automobile variants plus the current Cheat Menu Pro's automobile variant now total three, matching the engine limit.
- Compatibility checks also found that Cheat Menu Pro adds `prestige_good_sakuya_magic_broom` as a fourth engine variant. This separate conflict is documented for the combined playset.
- Updated the Chinese and English company documentation. Changes are confined to this mod; vanilla game files and Cheat Menu Pro files are preserved.

## Unreleased - Automotive Prestige Engines Fix

- Changed Global Automotive Industries' engine prestige good to vanilla `prestige_good_schichau_engines`, preserving its vanilla name and icon.
- Removed the mod's standalone `prestige_good_benz_engines` definition so vanilla plus this mod have three registered engine prestige variants, matching the engine limit.
- Updated the Chinese and English company documentation. Changes are confined to this mod; vanilla game files are preserved.

## Unreleased - Military Prestige Small Arms Fix

- Changed the Military Industrial Complex's small-arms prestige good to vanilla `prestige_good_generic_small_arms`, preserving its vanilla name and icon.
- Removed the mod's standalone `prestige_good_mauser_rifles` definition so small arms have three registered prestige variants, matching the engine limit.
- Changes are confined to this mod; vanilla game files and other companies' prestige-good definitions are preserved.

## Unreleased - First Prosperity Research Event

- Added the one-time player event `super_company_commercial.1` when the International Commercial Group is first detected as prosperous at a monthly country check.
- Its default option adds 8000 research progress to Joint-Stock Companies, 6000 to Banking, and 8000 to Central Banking, each equal to 80% of its era's base cost, stacking with existing progress. Effective percentages can differ with research-cost modifiers or era penalties.
- A saved country marker prevents repeat events after prosperity loss, dissolution, re-establishment, or save/load. Each already-researched technology is skipped independently, including if research finishes while the event is open; no event appears if all three are complete. Existing consumed milestones are not reset.
- Added Simplified Chinese and English event text and updated company descriptions. Currently prosperous existing saves qualify at their next monthly check; earlier prosperity cannot be reconstructed.

## Unreleased - Founding Executive Assignment Fix

- Fixed founder appointment losing the company scope inside `create_character.on_created`; save the new character and assign it in the caller's event context instead.
- Confirm the company's actual executive before recording a successful appointment.
- Added a monthly compatibility repair that reuses an already-generated, unassigned founder from affected saves without creating duplicates or undoing normal succession.

## Unreleased - Permanent Education Network

- Added a permanent Universal Education Network unlocked at the monthly country check when the player's International Commercial Group is prosperous.
- Each owned incorporated state receives +50 percentage points of education access and +0.10% literacy growth exactly once, including later incorporations and acquisitions. The unlock and awards survive loss of prosperity and company dissolution.
- Added Simplified Chinese and English descriptions and appended compatible monthly, incorporation, and ownership-change actions.

## Version 2.0.0 - Victoria 3 1.13 Rebalance

- Consolidated the roster to eight companies, renamed the mining company's internal key to match its role, and removed MTM without a legacy-save compatibility shell.
- Redistributed MTM's useful engine, shipbuilding, port, innovation, military-tech, company-slot, and Industrialist bonuses by company role.
- Rebuilt the industrial ratios so upstream resources remain stronger than processing and downstream production, while reducing old +500% to +800% supply spikes.
- Removed duplicate group-and-building throughput stacking.
- Replaced obsolete building and modifier keys with Victoria 3 1.13 equivalents, including the singular furniture, steel mill, and shipyard modifier names.
- Removed the full vanilla goods override, restoring current vanilla goods, electricity, transportation, obsession, and convoy rules.
- Removed prestige goods based on deprecated `manowars`/`ironclads`, fixed the Marconi radio texture path, and repaired multilingual localization encoding.
- Updated metadata and documentation for Victoria 3 1.13.11.
- Reworked railways from +125% throughput into a scale-and-profit model: +25% railway throughput, +100% infrastructure construction efficiency, and -75% infrastructure employee requirements.
- Moved the International Financial Group unlock from the late-game Investment Banks technology to Central Banking.

---

## Version 1.1.0 - Prestige Goods Trigger Fix

### English

#### Fixed Issues
- **Major Fix**: Resolved prestige goods trigger mechanism for companies with multiple prestige goods
- **Root Cause**: Companies with multiple prestige goods incorrectly had `prestige_goods_trigger` sections, which prevented proper triggering logic
- **Solution**: Removed `prestige_goods_trigger` sections from all companies with multiple prestige goods

#### Technical Details
- **Before**: All companies had `prestige_goods_trigger` sections, causing conflicts with multiple prestige goods logic
- **After**: Only companies with single prestige goods retain `prestige_goods_trigger` sections
- **Reference**: Aligned with official Victoria 3 and sample mod formats

#### Affected Companies
1. **Global Automotive Industries** - 3 prestige goods (Rolls Royce Automobiles, Mercedes Engines, Michelin Rubber)
2. **International Commercial Group** - 3 prestige goods (Savile Row Suits, Campbell Soup, Blue Mountain Coffee)
3. **Global Construction Group** - 2 prestige goods (Tiffany Glass, Krupp Steel)
4. **Military Industrial Complex** - 2 prestige goods (Mauser Rifles, Nobel Explosives)
5. **International Financial Group** - 2 prestige goods (Acid Free Paper, Swiss Tools)
6. **Tech Industrial Group** - 2 prestige goods (Edison Electricity, Marconi Radio)
7. **Mineral Smelting Corporation** - 4 prestige goods (Ural Iron, Silesian Coal, Rio Tinto Sulfur, Broken Hill Lead)

#### Correct Format Implementation
```txt
# Companies with multiple prestige goods - NO prestige_goods_trigger needed
company_example = {
    possible_prestige_goods = {
        prestige_good_item1
        prestige_good_item2
        prestige_good_item3
    }
    # No prestige_goods_trigger section
}

# Companies with single prestige good - prestige_goods_trigger required
company_example2 = {
    possible_prestige_goods = {
        prestige_good_single_item
    }
    
    prestige_goods_trigger = {
        custom_tooltip = {
            text = je_prestige_goods_complete_tt
            has_variable = prestige_good_single_item_var
        }
    }
}
```

---

### 中文

#### 修复的问题
- **重大修复**：解决了拥有多个名贵商品的公司触发机制问题
- **根本原因**：拥有多个名贵商品的公司错误地包含了 `prestige_goods_trigger` 部分，导致触发逻辑无法正常工作
- **解决方案**：移除所有拥有多个名贵商品的公司的 `prestige_goods_trigger` 部分

#### 技术细节
- **修复前**：所有公司都有 `prestige_goods_trigger` 部分，导致多个名贵商品逻辑冲突
- **修复后**：只有拥有单个名贵商品的公司保留 `prestige_goods_trigger` 部分
- **参考标准**：与维多利亚3官方和示例模组格式保持一致

#### 受影响的公司
1. **全球汽车工业集团** - 3个名贵商品（劳斯莱斯汽车、梅赛德斯发动机、米其林橡胶）
2. **国际商业集团** - 3个名贵商品（萨维尔街西装、坎贝尔汤品、蓝山咖啡）
3. **环球建设集团** - 2个名贵商品（蒂芙尼玻璃、克虏伯钢铁）
4. **军工联合体** - 2个名贵商品（毛瑟步枪、诺贝尔炸药）
5. **国际金融集团** - 2个名贵商品（无酸纸、瑞士工具）
6. **科技工业集团** - 2个名贵商品（爱迪生电力、马可尼无线电）
7. **矿物冶炼集团** - 4个名贵商品（乌拉尔铁矿、西里西亚煤炭、力拓硫矿、布罗肯希尔铅矿）

#### 正确格式实现
```txt
# 拥有多个名贵商品的公司 - 不需要 prestige_goods_trigger
company_example = {
    possible_prestige_goods = {
        prestige_good_item1
        prestige_good_item2
        prestige_good_item3
    }
    # 没有 prestige_goods_trigger 部分
}

# 拥有单个名贵商品的公司 - 需要 prestige_goods_trigger
company_example2 = {
    possible_prestige_goods = {
        prestige_good_single_item
    }
    
    prestige_goods_trigger = {
        custom_tooltip = {
            text = je_prestige_goods_complete_tt
            has_variable = prestige_good_single_item_var
        }
    }
}
```

---

## Version History

### Version 1.0.0
- Initial release of Stronger Basic Companies mod
- Added 8 new basic company types with enhanced modifiers
- Implemented prestige goods system for all companies
- Added custom icons and backgrounds for each company type

### Version 1.1.0
- Fixed prestige goods trigger mechanism
- Aligned with official Victoria 3 modding standards
- Improved compatibility with game mechanics
