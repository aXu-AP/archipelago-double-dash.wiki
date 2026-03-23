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
Some item boxes will give checks if the option is enabled.
- Luigi Circuit - Chomp Shortcut Box
  - Only in 100cc and higher
- Luigi Circuit - Last Curve Shortcut Box
  - Only in 100cc and higher
- Peach Beach - Hidden Pipe Box
- Peach Beach - Beach Jump Box
- Peach Beach - Fountain Box
- Mushroom Bridge - Pipe Box
- Mushroom Bridge - Sidewalk Box
- Mushroom Bridge - Bridge Box
  - Climb either side
- Daisy Cruiser - Cargo Area Box
- Wario Colosseum - Great Jump Box
- Dino Dino Jungle - Bridge Side Box

Location group: `Item Box`