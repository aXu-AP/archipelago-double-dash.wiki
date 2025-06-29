This page has explanation for some custom mechanics that are in MKDD AP.

## Item Boxes
As you unlock items for characters (either for specific character or for everybody) that item gets added to that character's item pool. The usual rule of getting better items at worse positions still apply, meaning you can't get a golden mushroom at 1st place, for example.

The items that aren't yet unlocked for that character, still take their space from the item pool, meaning that you can pull a blank from item box even if you have some items unlocked. Once you have unlocked all the items that are available in that seed for that character, they should always get an item from a box. This is something to consider when deciding the options for a game. Having a high number of items available (by setting `items_for_everybody`, `items_per_character` or `start_items_per_character` to a high value) might sound like a fun strategy to make less filler items, but it also dilutes the effect when you unlock an item. If there's 20 items per character available, unlocking 1 of them still means that on average you draw blanks 19/20 of the time from the boxes.

The character who is getting the item (usually the one in the rider's position) dictates which items are accessible. One strategy when choosing your characters is to have one character who has access to defensive items (bananas, green shells) and one who has recovery items (mushrooms, stars). When approaching an item box, switch the character who has currently needed items into backseat.

You can check which items you have unlocked on character selection screen or by using `/unlocked` command in the client. The character selection screen abbreviates the item names if they don't fit the screen. The abbreviations are as follows:

| Item | Abbreviation |
| --- | --- |
| Fake Item           | FI   |
| Banana              | Ba   |
| Giant Banana        | GBa  |
| Green Shell         | GrSh |
| Triple Green Shells | 3GS  |
| Bowser's Shell      | BoSh |
| Bob-omb             | Bo   |
| Yoshi Egg           | Eg   |
| Fireballs           | Fi   |
| Red Shell           | ReSh |
| Triple Red Shells   | 3RS  |
| Spiny Shell         | SpSh |
| Lightning           | Li   |
| Mushroom            | Mu   |
| Triple Mushrooms    | 3Mu  |
| Golden Mushroom     | GMu  |
| Chain Chomp         | CC   |
| Star                | St   |
| Heart               | He   |

## Item Synergy
If you select characters which have "item synergy", their item pools are shared. For example, if Mario has a mushroom and Luigi has a star unlocked, they both can get a star and a mushroom from item boxes. You can see the effect while selecting characters.
- The default pairs (Mario & Luigi, Peach & Daisy etc.) have item synergies.
- Wario, Waluigi, Petey Piranha and King Boo make for one synergy group.
- If both characters with synergy have the same item, its probability goes up for both.
  - Exceptions to this rule are items that are unlocked for everybody.
- Characters with item synergy get always the same item from double boxes.
