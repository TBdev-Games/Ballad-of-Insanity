# Randomizer

For a first run, choose an empty slot, open **Randomizer → Generate seed**, choose **Shuffle groups → Flexible**, then **Start with seed**. Confirm on the next screen. Use the Crossroads Sigil in Pause to save and return.

## Shuffle groups

Choose a protection tab and confirm to load its starting groups. Moving the cursor alone changes nothing. Matching numbers mix rewards. **Off** keeps the original pickup. Arrows skip unavailable groups.

- **Strict** keeps progression in Group 1. Equipment, consumables, collectibles, money, DSS cards and spell books share Group 2.
- **Flexible** combines progression with equipment, consumables, collectibles, money and spell books. DSS cards stay in Group 2 because enemies drop them.
- Both defaults leave enemy drops, Souls, stat upgrades, furniture and merchant stock off. You can enable each separately.
- **None** mixes all categories except Furniture and Merchants by default without route checks. Furniture and merchant stock are opt-in. The campaign can be impossible.

Confirming a protection tab resets the item groups. Game groups and hints stay as set. To keep a custom combination, save a personal preset. The Progression, Classic, Mixed and Chaos presets remain available.

## Finishing a campaign

Strict and Flexible check for a route to Chaos, Dracula II and Dracula Wraith in the same campaign. Some optional pickups can remain out of reach. Flexible can place required rewards at eligible fixed pickups and in starting merchant stock. Break all four sections of Legion's shell before defeating its core to earn its shuffled reward. No required item is assigned to Legion.

## Optional stock

Expand Merchants and assign each shop the same group as the rewards you want to mix. Visit Hammer in Aria or the traveling merchant in Harmony and choose Buy. The selection follows the original shop's unlock conditions. Check the recipient and price, then confirm. Each shuffled slot sells once. Close the shop and use the Crossroads Sigil or a save room to keep your purchase permanently. Aria's Sleep and Harmony's menu Save create a one-use quicksave. Continue resumes it once, leaving the last permanent checkpoint intact. Discarding progress restores your last permanent save, including gold and stock.

Flexible can put required items in Hammer's initial stock after his rescue or in the common stock shared across Harmony's merchants. Later stock can hold progression only under None. Each shop left off keeps its original stock. Circle has no shop.


## Game groups

Open **Randomizer → Generate seed → Game groups**. Use Left and Right or select a castle to change its group. The digits follow Aria, Circle and Harmony in that order. Each game can be Off (0), 1, 2, 3 or Random (R).

Random rolls with the seed. It never picks Off. Fixed games keep their selections. Each distinct arrangement that fits your choices has the same chance. With all three on Random, that gives 20% each for all together, all separate, or each of the three possible pairs. The Generate seed screen shows the rolled numbers. Open Game groups to see your selections. Reroll seed draws again and can repeat a grouping. A shared seed reproduces the roll. A preset remembers which games are Random.

- **111** lets all three castles exchange rewards.
- **123** shuffles each castle independently.
- **112** mixes Aria and Circle. Harmony shuffles on its own.
- **110** mixes Aria and Circle. Harmony keeps its original pickups.
- **120** shuffles Aria and Circle separately. Harmony keeps its original pickups.
- **001** shuffles Harmony alone. **000** keeps all original pickups.

Two rewards can trade places only if both their game groups and their item groups match and are enabled. A reward always goes to its original hero. Restore defaults on this screen returns to 111.

**Route hints** controls guidance in the Journal.

## Reuse a run or its settings

- **Reroll seed** keeps the settings and generates a new placement seed.
- **Save preset / Share → Copy seed code** copies a BOI code with settings and placements determined by the seed. Use the same Ballad version to reproduce the layout.
- **Copy preset code** copies a SET code for the settings alone. Personal presets also let you reuse settings locally.
- In an empty slot choose **Randomizer → Import seed / preset**. Paste the entire code, including its checksum. Review the settings before starting. An identical campaign starts fresh with the same layout. It does not import a save or reproduce random enemy drop rolls.

Check **Journal → Hero tracker** after saving to see which hero owns a progression reward. Return to the game and use a save point or the Crossroads Sigil if you have unsaved pickups.


## Pickups

Pickups and Merchants can stay open together. Select a heading to collapse it. Back keeps your settings and returns to Generate seed. Money covers 18 fixed gold pickups in Aria. Matching groups can put that gold in other castles. It always goes to Soma. Candles and random gold drops keep their usual behavior. Collectibles includes the three Ancient Books and Castle Maps 1 and 3. Spell books are a separate category. Older presets keep Money off and apply their merchant setting to both shops.

## Sharing codes

New seeds use BOI-6 with 128 random bits encoded as 22 case-sensitive Base64URL characters. Copy the full code including its checksum. A SET-5 code shares the settings alone. Importing an older BOI-1, BOI-2, BOI-3, BOI-4 or BOI-5 code keeps its original placements. Generate new seed upgrades the settings and rerolls. Older SET-1, SET-2, SET-3 and SET-4 presets still load. Cross-game on becomes 111 and off becomes 123. Earlier versions cannot read new codes.
