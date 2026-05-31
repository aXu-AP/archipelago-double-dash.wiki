MKDD AP gives you item unlocks by racing in various modes and with different character and kart combinations. On this pages are listed the exact conditions for unlocking all the checks and also what location name groups there are (can be used for excluding locations from having important items, for example).

## Cup Related Locations
Following locations are per normal cups.
- [cup] Finish
  - Given when you finish a cup and enter the award ceremony. Given once per cup, no vehicle class specific variants.
  - Location group: `Finish Cup`
- [cup] Perfect
  - Given when you finish a cup with 40 points. Given once per cup, no vehicle class specific variants.
  - Location group: `Perfect Cup`
- [cup] Gold/Silver/Bronze [cc]
  - Given when you finish a cup with a certain ranking or better. Given once per cup and vehicle class (cc) combination.
  - Winning a cup with higher cc gives lower cc checks as well.
  - Location groups: `Gold Cup`, `Silver Cup`, `Bronze Cup`
- [cup] Gold [cc] (Trophy)
  - Gives you a Trophy when getting gold in a cup.
  - Winning a cup with higher cc gives lower cc checks as well.
  - If option Grand Prix Trophies is set to false, these locations don't exist.
  - Location group: `Cup Trophy`

There's also location groups for each cup: `Mushroom Cup`, `Flower Cup`, `Star Cup`, `Special Cup`.

All Cup Tour has only 1 location:
- All Cup Tour Gold
  - Given when finishing All Cup Tour at first place on any vehicle class.
  - This location always contains Victory item, marking goal completion.

## Course Related Locations
- [course] Finish
  - Given when you finish a course in grand prix or time trials.
  - Location group: `Finish Course`
- [course] 1st
  - Given when you finish a course in first place in grand prix.
  - Location group: `Finish First`
- [course] Take The Lead
  - Given when you get into first place any time after the first lap for each course in grand prix.
  - Location group: `Take The Lead`
- [course] Time Trial in [mm:ss]
  - Given when you finish a course in a certain time in time trials.
  - List of tracks and times:
    - Luigi Circuit Time Trial in 1:35
    - Peach Beach Time Trial in 1:30
    - Baby Park Time Trial in 1:20
    - Dry Dry Desert Time Trial in 2:00
    - Mushroom Bridge Time Trial in 1:40
    - Mario Circuit Time Trial in 1:55
    - Daisy Cruiser Time Trial in 2:05
    - Waluigi Stadium Time Trial in 2:10
    - Sherbet Land Time Trial in 1:40
    - Mushroom City Time Trial in 2:00
    - Yoshi Circuit Time Trial in 2:15
    - DK Mountain Time Trial in 2:25
    - Wario Colosseum Time Trial in 2:35
    - Dino Dino Jungle Time Trial in 2:20
    - Bowser's Castle Time Trial in 3:05
    - Rainbow Road Time Trial in 3:30
  - Location groups: `Time Trial Good Time`, `Time Trial`
- [course] Defeat Staff Ghost
  - Given when you get faster time than prerecorded staff ghosts in time trials.
  - This is considered a hard task even for seasoned Mario Kart players, so these locations are disabled by default!
  - Staff ghosts are unlocked automatically when you start playing the randomizer.
  - There's a known bug where the ghosts become desynced ([#41](https://github.com/aXu-AP/archipelago-double-dash/issues/41)). This bug doesn't affect finishing the locations, as your time is checked against the staff times themselves, not the ghost directly.
  - Location groups: `Time Trial Staff Ghost`, `Time Trial`

Course related locations are granted only once, there's no vehicle class specific variants.

There's also location groups for each course: `Luigi Circuit`, `Peach Beach`, `Baby Park`, `Dry Dry Desert`, `Mushroom Bridge`, `Mario Circuit`, `Daisy Cruiser`, `Waluigi Stadium`, `Sherbet Land`, `Mushroom City`, `Yoshi Circuit`, `DK Mountain`, `Wario Colosseum`, `Dino Dino Jungle`, `Bowser's Castle`, `Rainbow Road`.

## Combo Locations
- Win Gold With a Light/Medium/Heavy/Parade Kart
  - Given when you finish any cup in first place on any vehicle class using a kart of certain weight class (or the Parade Kart, which doesn't belong to any one class).
  - These locations aren't in any location groups.
- Win With [character] and [character]
  - Given when you win a race with a default character pair (Mario and Luigi, for example).
  - Location group: `Win With Certain Characters`
- Win With [character] driving [kart]
  - Given when you win a race with a character using their own default kart (Mario and Red Fire, for example).
  - Location group: `Win With Certain Characters`
- Win in [course] With [character]
  - Given when you win a race in a character's namesake course using that character.
    - Win in Luigi Circuit With Luigi
    - Win in Peach Beach With Peach
    - Win in Baby Park With Baby Mario and Baby Luigi
    - Win in Mario Circuit With Mario
    - Win in Daisy Cruiser With Daisy
    - Win in Waluigi Stadium With Waluigi
    - Win in Yoshi Circuit With Yoshi
    - Win in DK Mountain With Donkey Kong
    - Win in Wario Colosseum With Wario
    - Win in Bowser's Castle With Bowser
  - Location group: `Win With Certain Characters`


## Item Box Locations
Depending of `item_boxes_as_locations` and `add_custom_item_boxes` you get checks from collecting item boxes. Boxes that haven't yet been collected are darker and textureless in appereance to easily identify them.

Location group: `Item Box`

### Luigi Circuit
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| First U-turn | 7 | | |
| Last Turn | 5 | | |
| 50cc First Straight | 4 | | |
| 50cc Second Straight | 4 | | |
| 100cc Center | 4 | | Requires 100cc or higher |
| 100cc Chomp Shortcut | 2 | ✔ | Requires 100cc or higher |
| 100cc Last Turn Shortcut | 2 | ✔ | Requires 100cc or higher |

### Peach Beach
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Hidden Pipe | 1 | ✔ | |
| First Turn | 5 | | |
| Beach Jump | 2 | ✔ | |
| Under Arc | 6 | | |
| Ramp | 6 | | |
| Fountain | 2 | ✔ | |
| Behind Cargo | 1 | ✔ | Custom, replaces Under Arc Box 6 |

### Baby Park
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| First Turn | 7 | | |
| Second Turn | 7 | | |
| Outer Edge | 1 | ✔ | Custom, replaces Second Turn Box 1 |

### Dry Dry Desert
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Start | 4 | | |
| First Turn | 5 | | |
| Before Sand Pit | 4 | | |
| After Sand Pit | 4 | | |
| Between Pokeys | 1 | ✔ | |
| Sand Hills | 5 | | |
| Last Pokeys | 4 | | |
| Sphinx | 1 | ✔ | Custom, replaces Sand Hills Box 3 |

### Mushroom Bridge
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Left Lane | 2 | | Moving boxes |
| Right Lane | 2 | | Moving boxes |
| Pipe | 1 | ✔ | |
| First Tunnel | 3 | | |
| Sidewalk | 1 | ✔ | |
| Second Tunnel | 3 | | |
| Bridge | 3 | | |
| Bridge Top | 2 | ✔ | |
| Toad House | 1 | ✔ | Custom, replaces Bridge Box 2 |

### Mario Circuit
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Start | 5 | | |
| Before Tunnel | 4 | | |
| Near Goombas | 6 | | |

### Daisy Cruiser
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| First | 5 | | |
| Dining Hall | 8 | ✔ | |
| Cargo Hatch | 2 | | |
| Cargo Area | 1 | ✔ | |
| Deck | 5 | | |

### Waluigi Stadium
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Start | 4 | | |
| First Jump | 1 | | |
| Second Jump | 1 | | |
| Near Big Puddle | 4 | | |
| First Piranha | 4 | | |
| Second Piranha | 4 | | |
| After Piranhas | 4 | | |
| Last Jump | 1 | ✔ | |
| Under Second Jump | 1 | ✔ | Custom, replaces First Piranha Box 4 |

### Sherbet Land
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Start | 4 | | |
| Tunnel Beginning | 3 | | |
| Tunnel End | 3 | | |
| After Tunnel | 3 | | |
| Before Ice | 5 | | |
| On Ice | 4 | ✔ | |
| Under Freezie | 1 | ✔ | Custom, replaces Before Ice Box 5 (hidden under one of the ice blocks) |

### Mushroom City
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Start | 4 | ✔ | |
| Alley | 1 | ✔ | |
| First Block | 1 | | Moving box |
| Outer Route | 2 | | Moving boxes |
| Crossroad | 1 | | |
| After City | 4 | | |
| Ramp | 3 | | |
| Last Straight Left Lane | 2 | | Moving boxes |
| Last Straight Right Lane | 3 | | Moving boxes |
| Mushroom City | 1 | ✔ | Custom, replaces After City Box 4 (hidden in last straight in wrong direction) |

### Yoshi Circuit
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| First Turn | 4 | | |
| Before Tunnel | 4 | | |
| After Tunnel | 4 | | |
| Before U-turn | 4 | | |
| Tunnel Shortcut | 2 | ✔ | Can be accessed without boost by going in reverse |
| Last Straight | 5 | | |

### DK Mountain
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Start | 4 | | |
| Mountain Top | 4 | | |
| Cliff U-turn | 4 | | |
| Hairpin Turn | 5 | | |
| Mountain Top | 1 | ✔ | Custom, replaces Cliff U-turn Box 4 |

### Wario Colosseum
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| First Jump | 1 | | |
| Second Jump | 1 | | |
| Before Big Jump | 5 | | |
| After Spiral | 4 | | |
| Wide Curve | 5 | | |
| Before Pit | 4 | | |
| Pit Left | 2 | | |
| Pit Jump | 1 | ✔ | |
| Pit Right | 2 | | |
| After Pit | 6 | | |
| Last Jump | 4 | | |
| Cage Top | 1 | ✔ | Custom, replaces After Pit Box 6 (requires a precise jump to the side of the cage) |

### Dino Dino Jungle
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| First Turn | 4 | | |
| Over Logs | 2 | ✔ | |
| Under Dino | 4 | | |
| Bridge | 2 | ✔ | |
| Cave | 3 | | |
| Cave Shortcut | 1 | ✔ | |
| After Cave | 4 | | |
| Last Straight | 4 | | |

### Bowser's Castle
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Entrance | 4 | | |
| Lava Room Left | 2 | | |
| Lava Room Right | 2 | | |
| Spinning Fire | 4 | ✔ | |
| Balcon | 4 | | |
| Cannon Room First | 3 | | |
| Cannon Room Second | 3 | | |
| Behind Start | 1 | ✔ | Custom, replaces Balcon Box 4 (hidden behind the wall right of finish line) |

### Rainbow Road
| Group name | No. of boxes | Interesting locations | Notes |
| --- | --- | --- | --- |
| Downhill | 4 | | |
| U-turn | 4 | | |
| Spiral | 4 | | |
| After Spiral | 4 | | |
| Big Pipe | 4 | | |
| Last Jump | 4 | | |
| Under Jump | 1 | ✔ | Custom, replaces U-turn Box 5 (hidden in the straight in wrong direction) |

## Shortcut Locations
If `shortcuts_as_locations` is enabled, you get checks from doing shortcuts succesfully. Shortcuts need to be done in timely manner, meaning offroad shortcuts require a boost item (any mushroom, star or in some cases chain chomp).
For more visual guide on how to complete the checks, see video: https://youtu.be/VCr30a5HEvY

- Dry Dry Desert - Survive Sand Pit
  - Go through the center of the sand pit and survive.
  - Requires a star.
- Dry Dry Desert - Last Sign Shortcut
  - Go under the "Sunshine Parts" advertisement sign.
  - Requires a boost item (a single mushroom can do it, but you might end up in offroad).
- Mushroom Bridge - Toad House Shortcut
  - Go right after the first tunnel and follow the road.
  - Requires a boost item.
- Mario Circuit - Chain Chomp Shortcut
  - Where the chain chomp is, bypass the first tree on the left side and the chain chomp also.
  - Requires a boost item or chain chomp.
- Daisy Cruiser - Pool Shortcut
  - After going down the first stairs, take a tight turn to the right and go around the pool from the other side.
  - No item requirements.
- Waluigi Stadium - Pond Shortcut
  - After the second jump cut through the mud.
  - Requires a boost item.
- Sherbet Land - Last Turn Shortcut
  - Where the Freezies are, bypass the pillar from the left side through the snow.
  - No item requirements.
- Mushroom City - Bridge Shortcut
  - At the last straight, bypass the bridge by staying right.
  - Requires a boost item.
- Yoshi Circuit - Arc Shortcut
  - At Yoshi's "hand", jump over the moat.
  - Requires a boost item or chain chomp.
  - Completeable on 100cc or higher (or 50cc if `faster_50cc_100cc` is enabled).
- Yoshi Circuit - Tunnel Shortcut
  - Shortly after the tunnel, jump off the road over a slight grass ramp.
  - Requires a boost item or chain chomp.
  - Completeable on 100cc or higher (or 50cc if `faster_50cc_100cc` is enabled).
- DK Mountain - Hairpin Turn Shortcut
  - After the cliff section, take a tight turn to the right and fall to the road below.
  - No item requirements.
- Dino Dino Jungle - Bridge Shortcut
  - Take the narrow bridge with boost panels on it.
  - No item requirements.
- Dino Dino Jungle - Cave Shortcut
  - In the cave, use the ramp on the right.
  - Requires a boost item or chain chomp.
  - Completeable on 100cc or higher (or 50cc if `faster_50cc_100cc` is enabled).
- Bowser's Castle - Cannon Room Shortcut
  - In the room with Bowser shooting fireballs at you, go straight and drop down to the road below.
  - With slow karts it's easier to stay on the right side of the road and drive straight.
  - With fast karts it's possible to stay on the left side of the road and start drifting before the jump.
  - No item requirements.

Location group: `Shortcut`
