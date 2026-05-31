This page has explanation for some custom mechanics that are in MKDD AP.

## Item Boxes
As you unlock items for characters (either for specific character or for everybody) that item gets added to that character's item pool. The usual rule of getting better items at worse positions still apply, meaning you can't get a golden mushroom at 1st place, for example.

The items that aren't yet unlocked for that character, still take their space from the item pool, meaning that you can pull a blank from item box even if you have some items unlocked. Once you have unlocked all the items that are available in that seed for that character, they should always get an item from a box. This is something to consider when deciding the options for a game. Having a high number of items available (by setting `items_for_everybody`, `items_per_character` or `start_items_per_character` to a high value) might sound like a fun strategy to make less filler items, but it also dilutes the effect when you unlock an item. If there's 20 items per character available, unlocking 1 of them still means that on average you draw blanks 19/20 of the time from the boxes.

If guaranteed items option is enabled, the game will ensure you get some item as long as one is unlocked that's appropriate at your position. See the table below to see what items are guaranteed at what positions.

Frantic items option makes the chances of getting any given item more equal. It can be configured to be somewhere between 0 and 100, where 0 is vanilla probabilities and 100 means every item has equal chance of appearing at any given rank (with exclusion of spiny shells on 1st).

The character who is getting the item (usually the one in the rider's position) dictates which items are accessible. One strategy when choosing your characters is to have one character who has access to defensive items (bananas, green shells) and one who has recovery items (mushrooms, stars). When approaching an item box, switch the character who has currently needed items into backseat.

You can check which items you have unlocked on character selection screen or by using `/unlocked` command in the client. The character selection screen abbreviates the item names if they don't fit the screen. The abbreviations are as follows:

| Item | Abbreviation | Guaranteed at |
| --- | --- | --- |
| Fake Item           | FI   | 1st |
| Banana              | Ba   | 1st |
| Giant Banana        | GBa  | 1st |
| Green Shell         | GrSh | 1st |
| Triple Green Shells | 3GS  | 3rd |
| Bowser's Shell      | BoSh | 3rd |
| Bob-omb             | Bo   | 2nd |
| Yoshi Egg           | Eg   | 2nd |
| Fireballs           | Fi   | 2nd |
| Red Shell           | ReSh | 3rd |
| Triple Red Shells   | 3RS  | 4th |
| Spiny Shell         | SpSh | 7th |
| Lightning           | Li   | 8th |
| Mushroom            | Mu   | 4th |
| Triple Mushrooms    | 3Mu  | 6th |
| Golden Mushroom     | GMu  | 6th |
| Chain Chomp         | CC   | 7th |
| Star                | St   | 7th |
| Heart               | He   | 6th |

## Item Synergy
If you select characters which have "item synergy", their item pools are shared. For example, if Mario has a mushroom and Luigi has a star unlocked, they both can get a star and a mushroom from item boxes. You can see the effect while selecting characters.
- The default pairs (Mario & Luigi, Peach & Daisy etc.) have item synergies.
- Wario, Waluigi, Petey Piranha and King Boo make for one synergy group.
- If both characters with synergy have the same item, its probability goes up for both.
  - Exceptions to this rule are items that are unlocked for everybody.
- Characters with item synergy get always the same item from double boxes.
