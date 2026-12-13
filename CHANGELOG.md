# Changelog

[2.2.0]: https://github.com/johnarp/galactas-guide/releases/tag/v2.2.0
[2.1.0]: https://github.com/johnarp/galactas-guide/releases/tag/v2.1.0
[2.0.0]: https://github.com/johnarp/galactas-guide/releases/tag/v2.0.0
[1.8.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.8.0
[1.7.5]: https://github.com/johnarp/galactas-guide/releases/tag/v1.7.5
[1.7.4]: https://github.com/johnarp/galactas-guide/releases/tag/v1.7.4
[1.7.3]: https://github.com/johnarp/galactas-guide/releases/tag/v1.7.3
[1.7.2]: https://github.com/johnarp/galactas-guide/releases/tag/v1.7.2
[1.7.1]: https://github.com/johnarp/galactas-guide/releases/tag/v1.7.1
[1.7.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.7.0
[1.6.1]: https://github.com/johnarp/galactas-guide/releases/tag/v1.6.1
[1.6.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.6.0
[1.5.2]: https://github.com/johnarp/galactas-guide/releases/tag/v1.5.2
[1.5.1]: https://github.com/johnarp/galactas-guide/releases/tag/v1.5.1
[1.5.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.5.0
[1.4.3]: https://github.com/johnarp/galactas-guide/releases/tag/v1.4.3
[1.4.2]: https://github.com/johnarp/galactas-guide/releases/tag/v1.4.2
[1.4.1]: https://github.com/johnarp/galactas-guide/releases/tag/v1.4.1
[1.4.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.4.0
[1.3.1]: https://github.com/johnarp/galactas-guide/releases/tag/v1.3.1
[1.3.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.3.0
[1.2.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.2.0
[1.1.1]: https://github.com/johnarp/galactas-guide/releases/tag/v1.1.1
[1.1.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.1.0
[1.0.1]: https://github.com/johnarp/galactas-guide/releases/tag/v1.0.1
[1.0.0]: https://github.com/johnarp/galactas-guide/releases/tag/v1.0.0

## [2.2.0] - 2026-12-13

### Added

- Dracula
- Toggle to disable the 'Browse heroes' button on the home page
- Doomsday theme
- Doom theme and respective font

### Changed

- Tweaked Symbiote and X-Men themes

## [2.1.0] - 2026-11-13

### Added

- Nightcrawler
- Alchemax and Blasphemy themes
- Timestamp to export file

### Changed

- All Champion icons are compressed to reduce file sizes
- Organized and sorted themes
- Improved Thebes theme

## [2.0.0] - 2026-11-10

This project has been rebuilt from the ground-up. The overhaul was intended to remove bloat and focus primarily on proficiency tracking and mobile devices. Other websites, like [Marvel Rivals Proficiency Calculator](https://mr-calculator.github.io/) and [PSYLOCKE.GG](https://psylocke.gg/), have the more advanced features Galacta's Guide had, but better implemented.

### Added

- Theme creator
- Auto-track option
- Option to disable Lord and/or Champion icons
- Option to ignore articles when sorting
- Optionally coloured rank names
- Number of heroes tracked, average proficiency/difficulty, top/lowest 3, and closest to ranking/levelling up in Statistics
- Option to show a "Custom" tag on custom Heroes
- Option to show each Hero's ID
- Option to show the difficulty on the Hero's card
- Option to show the release on the Hero's card
- Option to colour the difficulty and release
- Dynamic version number in settings
- Credits in settings
- Lord/Champion icons for multi-form Hero's other forms (e.g., Hulk and Monster Hulk, not just Bruce)
- Install as app on mobile

### Changed

- Overhauled design and structure
- Statistics is its own page
- Settings is now a pop-up (and redesigned)
- 'Tracker' is now 'Heroes'
- Creator is built-into Heroes
- Improved proficiency modal with a banner and silhouette image
- Reverse sorting options are replaced with an arrow
- Bookmark button can be disabled
- Heroes are stored as their IDs and are searched instead of hardcoded
- 'X' icon in searchbar looks better
- Exported `.json` is formatted and readable
- All settings are toggles instead of separate On/Off buttons
- Removed `CREDITS.md` and put contents in the [`README`](./README.md)
- [`NOTICE`](./NOTICE.md) contents and changed to a Markdown file

### Removed

- Profiles and personalization (e.g., names, level, displayed hero, etc.)
- All built-in Costumes
- GitHub and GitLab issue templates
- Report Issue from settings
- Supported Costumes from settings
- Abilities from creator
- Hover and tracking outline
- Dropdown when clicking on proficiency breakdown Hero count
- Test profile

### Fixed

- Multi-role Heroes show all colours as their background
- Card/icon sizing on mobile
- Equipping lots of Champion icons now doesn't degrade performance
- Rivals theme (as a whole)
- Can use keyboard in proficiency modal

## [1.8.0] - 2026-11-03

### Added

- Costume adder
- The Hood
- Gorr the God Butcher
- Costumes (July 31 - August 7, 2026)

## [1.7.5] - 2026-07-26

### Added

- Costumes (July 17-24, 2026)

## [1.7.4] - 2026-07-11

### Added

- Jubilee Champion icon
- Season 9 & 9.5 colors in `app/seasons.json`

## [1.7.3] - 2026-07-09

### Added

- Jubilee
- Search aliases (Hulk, Spidey, Bucky)
- New Costumes (week of July 10)

### Changed

- Exported `.json` is formatted and readable

## [1.7.2] - 2026-07-03

### Added

- Export `.json` filenames include Profile Name
- July 3 Costumes

## [1.7.1] - 2026-06-26

### Added

- Champion (animated) icons

### Fixed

- Mantis is now a Strategist
- Removed smooth corners on nameplates

### New Costumes

> Season 8 costumes (up to June 26)

#### Legendary

- Black Widow - Aquatic Assassin (+ Golden Gossamer, Toxic Trace)
- Daredevil - Sonar Savior
- Doctor Strange - Nautical Mystic (+ Crimson Conjurer, Magical Mint)
- Emma Frost - White Wave Queen (+ Caviar Black, Ravishing Red)
- Iron Man - Iron Samurai
- Luna Snow - Sonic Trailblazer (+ Citrus Spark, Purple Pulse)
- Magik - Soulless Sword (+ Green Glow, Neon Nemesis)
- Peni Parker - Peni Parker: The Freshman (+ Berry Blast, Frosty Fall)
- Rogue - Starlit Rebel (+ High Noon, Midnight Mirage)

#### Epic

- Captain America - Primal Patriot
- Deadpool - Monster King
- Gambit - Barrier Buster
- Hela - Savage Monarch
- Iron Fist - Shou-Lao's Champion (Recolor of Shenloong's Champion)
- Magneto - Untamed Overlord
- Mantis - Mandy Celestine: The Greeter
- Mister Fantastic - Fantastic Beach Dad
- Phoenix - White Crown Phoenix
- Spider-Man - Coastal Wall-Crawler
- Star-Lord - Glory Gunner
- Thor - Unworthy Thor
- Ultron - Cybernetic Drip
- Wolverine - X-2099

#### Rare

- Devil Dinosaur - Tropical Beast
- Human Torch - Silver Spark
- Mantis - Starlit Madonna
- Rogue - Will of Galacta
- Storm - Will of Galacta
- The Thing - Infinity Thing
- Wolverine - Will of Galacta

## [1.7.0] - 2026-06-19

### Added

- Profile customization with nameplates and Hero display
- Account level with explanatory popup
- More detailed proficiency breakdown
- Issue template and label for GitHub and GitLab for costume requests
- Link in costume modal and supported costumes to costume request template
- Cyclops' nameplate
- Test profile

### Changed

- Improved the colours in the Season card background mode
- Favourite icon and primary button colour in X-Men theme
- Iron Fist's Shenloong Champion from Rare to Epic
- README preview images

### New Costumes

> - Remaining Season 6 & 7 Costumes
> - Misc.
>   - Black Cat - Wild Card (+ Pink Purr, Purple Prowl) [Legendary]
>   - Cloak & Dagger - Coastal Couple (+ Sapphire Splash, Sunset Shores)
>   - Deadpool - IGNITE Series 2026 [Epic]
>       - All costumes in this set are recolors of 100 Thieves' costume alphabetically
>   - Groot - Ironwood Serpent [Epic]

#### Legendary

- Black Cat - Wild Card (+ Pink Purr, Purple Prowl)
- Captain America - Brett Hendrick: The Star
- Cloak & Dagger - Coastal Couple (+ Sapphire Splash, Sunset Shores)
- Cloak & Dagger - Daring Duo (+ Darkened Day, Twisted Thorns)
- Invisible Woman - Riann Landau: The Debater (+ Pine Opposition, Royal Blue Rebuttal)
- Iron Man - Iron Mariner
- Jeff the Land Shark - Duck Defender (+ Green Bill, White Waddle)
- Luna Snow - Disco Pop (+ Jade Jewel, Night Nebula)
- Peni Parker - Badlands Lullaby (+ Cerulean Corruption, Toxic Tint)
- Psylocke - Chouko Takahashi: The Prodigy (+ Cobalt Charm, Sporty Tea)
- Spider-Man - Peter Parker: The Photographer
- Thor - Boogie Bolt (+ Purple Pulse, Shadow Shock)
- Venom - Space Corsair

#### Epic

- Adam Warlock - Living Tribunal
- Angela - Ace of Spades
- Blade - Starlit Shadow
- Deadpool - IGNITE Series 2026 (+ All Variants)
- Doctor Strange - Phantom Sorcerer
- Emma Frost - Black Queen of the Marauders
- Emma Frost - Queen of Diamonds
- Groot - Ironwood Serpent
- Hela - Disco of the Dead
- Jeff the Land Shark - 8-Bit Bash
- Loki - Low-Key Loki
- Loki - Twilight Aurora (Recolor of The Avengers)
- Mantis - Black & Gold
- Mantis - Galactic Gladiator
- Mister Fantastic - Danum Ket: The Professor
- Moon Knight - Eclipse Knight
- Moon Knight - King of Clubs
- Namor - Sea Samba
- Psylocke - Once-Captive Corsair
- Rocket Raccoon - Giant Panda
- Spider-Man - Groovy Swing
- Spider-Man - Marvel Cosmic Invasion
- Squirrel Girl - Maureen Allene: The Programmer
- Star-Lord - Groovy Guardian
- The Punisher - Marauder Marksman
- Thor - Low-Key Thor
- Venom - Marvel Cosmic Invasion
- Wolverine - Winter Soldier

#### Rare

- Black Cat - Gilded Shadow
- Blade - Vampire Slayer
- Daredevil - Will of Galacta
- Deadpool - Wade Wilson: The Spirit Squad
- Deadpool - Workwear Woes
- Gambit - Will of Galacta
- Invisible Woman - Will of Galacta
- Scarlet Witch - Will of Galacta
- Star-Lord - Luminous Legend
- Ultron - Will of Galacta
- White Fox - Rosy Recon

## [1.6.1] - 2026-06-16

### Added

- X-Men theme

### Fixed

- Modal icon now updates live when you select Lord/Champion
- Show role icon setting now works when in icon mode

### New Costumes

> Remaining Season 5 Costumes

#### Legendary

- Cloak & Dagger - Ice Pas de Deux
- Doctor Strange - Bleeker Street Strut
- Invisible Woman - Disappearing Dessert
    - Alluring Apple
    - Mango Magic
- Luna Snow - Cherry Delight
    - Blueberry Ice
    - Fruit Cake Flurry
- Magik - New Millennia Might
- Peni Parker - Snow-SP//dr
- Squirrel Girl - Tinsel Tail

#### Epic

- Blade - Restful Recovery
- Daredevil - Not Daredevil
- Gambit - Thieves Guildmaster
- Human Torch - Jack of Hearts
- Iron Man - Mark I
- Magneto - Black & Gold
- Magneto - Temporal Tyrant
- Rocket Raccoon - Rocket of the Rafters
- The Punisher - Franken-Castle
- Thor - God of Winter
- Winter Soldier - Winter Buckaroo

#### Rare

- Gambit - Crimson Heart
- Groot - Big Buddy
- Iron Fist - Shenloong Champion
- Iron Fist - Will of Galacta
- Phoenix - Will of Galacta
- Rogue - Searing Spellstripe

## [1.6.0] - 2026-06-13

### Added

- Cyclops
- Season card background mode
- Show role icon toggle
- GitLab information in [README](./README.md)

### New Costumes

> - Cyclops' launch costumes
> - Remaining Season 4 costumes

#### Legendary

- Invisible Woman - Azure Shade (+Recolors)
- Jeff the Land Shark - Jeff O'Lantern
- Moon Knight - Moon Knight Mech
- Psylocke - Fleeting Butterfly (+Recolors)
- The Punisher - Aqua Arsenal (+Recolors)

#### Epic

- Cyclops - Weapon M
- Hawkeye - Old Man Hawkeye
- Loki - Immortal Firebird
- Magneto - The Trial of Magneto
- Scarlet Witch - The Queen of the Dead
- Spider-Man - Black & Gold
- Storm - Judicator Xiezhi
- The Thing - Verdant Vanguard (Recolor of Rocky Tide)
- Thor - Lightning Fast
- Ultron - Wasteland Robot
- Wolverine - Dog Brother X

#### Rare

- Angela - Divine Dragon Wing
- Angela - Siriana's Silver
- Blade - Will of Galacta
- Cyclops - Futuristic Focus
- Cyclops - Shadowed Gaze
- Daredevil - Aurora Twilight
- Daredevil - Shenloong's Creed
- Mister Fantastic - Will of Galacta
- Rocket Raccoon - Will of Galacta
- Winter Soldier - Winter's Veil

## [1.5.2] - 2026-06-03

*[View on GitLab](https://gitlab.com/johnarp/galactas-guide/-/releases/v1.5.2)*

### Added

- Only/Exclude tracked filter in Tracker

### Changed

- Tracker, Creater, Favorite icons

### Fixed

- Missing White Fox Yoon Ji-Woo: The Leader icon

### New Costumes

> Remaining Season 3 Costumes

#### Legendary

- Cloak & Dagger - Polarity Bond
- Hela - Queen in Black
- Iron Man - Extrembiote Armor
- Phoenix - Chaos Phoenix
- Psylocke - Breezy Butterfly (+ Recolors)
- Scarlet Witch - Immortal Sovereign (Recolors)
- Scarlet Witch - Phoenix Chaos
- Venom - Reborn King in Black
- Winter Soldier - Polarity Soldier

#### Epic

- Black Panther - Phoenix Panther
- Black Widow - Phoenix Widow
- Doctor Strange - Old Man Strange
- Emma Frost - Phoenix Diamond
- Loki - Robe of Relaxation (+ Recolor)
- Magik - Phoenix Demon
- Namor - Phoenix King
- Peni Parker - Wasteland Mech
- Rocket Raccoon - Symbiote Raccoon
- Spider-Man - Black Suit
- The Thing - Sunshine Thing
- The Thing - Symbiote Thing
- Thor - Worthy Waves (+ Recolor)
- Wolverine - Weapon Phoenix

#### Rare

- Black Panther - Golden Panther
- Blade - Emerald Blade
- Hawkeye - Will of Galacta
- Mantis - Will of Galacta
- Phoenix - Emerald Flames

## [1.5.1] - 2026-05-25

### Added

- Source Code and Report Issue buttons in Settings

### New Costumes

> - Remaining Season 2 Costumes
> - Misc.
>   - Daredevil - Shadowed Start [Epic]

#### Legendary

- Groot - Yggroot
- Jeff the Land Shark - Sunshine Land Shark (+Recolors)
- Loki - Shin Sagi-Shi
- Scarlet Witch - Immortal Sovereign

#### Epic

- Adam Warlock - Immortal Avatar
- Black Widow - Red Runway Veil
- Bruce Banner - Joe Fixit
- Captain America - Captain Klyntar
- Captain America - Star Spangled Style
- Daredevil - Shadowed Start
- Emma Frost - X-Revolution
- Hela - Yami no Karasu
- Human Torch - Future Foundation
- Invisible Woman - Future Foundation
- Iron Fist - Binary Fist
- Iron Fist - Immortal Weapon of Agamotto
- Mantis - Flora Maiden
- Mister Fantastic - Future Foundation
- Moon Knight - Phoenix Knight
- Namor - Retro X-Uniform
- Peni Parker - Yatsukahagi
- Scarlet Witch - Chaos Gown
- Spider-Man - Future Foundation
- Squirrel Girl - Nut Rocker
- Squirrel Girl - Sunshine Squirrel
- Star-Lord - King of Spartax
- Storm - Ultimate Wind-Rider
- The Thing - Future Foundation
- Ultron - X-Tron
- Venom - Pink Bubble
- Wolverine - Patch
- Wolverine - Weapon X

#### Rare

- Emma Frost - Golden Diamond
- Emma Frost - Will of Galacta
- Magik - Will of Galacta
- Namor - Will of Galacta
- The Thing - The Unlimited
- Ultron - Mechanical Phantom

## [1.5.0] - 2026-05-19

### Added

- Image link fields in Creator
- Difficulty selection in Creator

### New Costumes

> Remaining Season 1 Costumes

#### Legendary

- Luna Snow - Mirae 2099 (+Recolors)
- Magik - Punkchild (+Recolors)

#### Epic

- Adam Warlock - Blood Soul
- Black Panther - Thrice-Cursed King
- Black Widow - Lion's Heartbeat
- Black Widow - Mrs. Barnes
- Bruce Banner - Punk Rage
- Human Torch - Negative Zone Gladiator
- Invisible Woman - Malice (+Recolors)
- Iron Man - Blood Edge Armor
- Iron Man - Steam Power
- Loki - Presidential Attire
- Magneto - King Magnus
- Mantis - Jade Maiden
- Mister Fantastic - The Maker
- Rocket Raccoon - Bounty Hunter
- Scarlet Witch - Emporium Matron
- Spider-Man - Marvel's Spider-Man 2
- Star-Lord - Lion's Mane
- The Thing - Trench Coat
- Venom - Lingering Imprin
- Winter Soldier - Blood Soldier (+Recolors)

#### Rare

- Adam Warlock - Will of Galacta
- Hela - Will of Galacta
- Human Torch - Blood Blaze
- Invisible Woman - Blood Shield
- The Thing - First Family
- Venom - Hyper Orange

## [1.4.3] - 2026-05-16

### Changed

- Devil Dinosaur color and prestige image

### New Costumes

> - Remaining Season 0 Costumes
> - Miscellaneous:
>   - Bruce Banner - Infinity Hulk
>   - Jeff the Land Shark - Devil Landshark

- Adam Warlock - Guardians of the Galaxy Vol. 3 [Epic]
- Adam Warlock - Cosmic Jade [Rare]
- Black Panther - Bast's Chosen [Epic]
- Black Panther - Galactic Claw [Epic]
- Bruce Banner - Infinity Hulk [Epic]
- Captain America - Captain Gladitor [Epic]
- Captain America - Galactic Talon [Epic]
- Captain America - Captain A.I.M.erica [Rare]
- Cloak & Dagger - Growth & Decay [Epic]
- Doctor Strange - God of Magic [Epic]
- Doctor Strange - Sorcerer Supreme of the Galaxy [Epic]
- Doctor Strange - Master of Black Magic [Rare]
- Groot - Holiday Happiness [Epic]
- Groot - Abies Algae [Rare]
- Hawkeye - Freefall [Epic]
- Hawkeye - Tiger's Eye [Rare]
- Hela - Goddess of Death [Epic]
- Hela - Ultimate [Rare]
- Iron Fist - Sword Master [Epic]
- Iron Man - Superior Iron Man [Epic]
- Jeff the Land Shark - Devil Landshark (+ Recolors) [Legendary]
- Jeff the Land Shark - Cuddly Fuzzlefin (+ Recolors) [Epic]
- Jeff the Land Shark - Incognito Dolphin [Epic]
- Loki - Loki Season 2 [Epic]
- Loki - Frost Giant [Rare]
- Luna Snow - Shining Star [Epic]
- Luna Snow - Minty Beats [Rare]
- Magik - Frozen Demon [Epic]
- Magik - Amethyst Armor [Rare]
- Magneto - Master of Magnetism [Epic]
- Magneto - Will of Galacta [Rare]
- Moon Knight - Lunar General [Legendary]
- Moon Knight - Mister Knight [Epic]
- Moon Knight - Golden Moonlight [Rare]
- Namor - Mauve Sub-Mariner [Rare]
- Peni Parker - Olive Skimmer [Rare]
- Psylocke - Vengeance (+ Recolors) [Epic]
- Psylocke - Kirisaki Sakura [Rare]
- Rocket Raccoon - Wild Winter [Epic]
- Rocket Raccoon - Rocky [Rare]
- Scarlet Witch - Nyx Weaver [Rare]
- Spider-Man - Spider-Man: No Way Home [Legendary]
- Spider-Man - Bag-Man Beyond [Epic]
- Spider-Man - Scarlet Spider [Rare]
- Squirrel Girl - Cheerful Dragoness [Epic]
- Squirrel Girl - Urban Hunter [Epic]
- Star-Lord - Master of the Sun [Epic]
- Star-Lord - Jovial Star [Rare]
- Storm - Mohawk Rock [Epic]
- The Punisher - Punisher 2099 [Epic]
- The Punisher - Camo [Rare]
- Thor - Thor: Love and Thunder [Legendary]
- Thor - Herald of Thunder [Epic]
- Thor - Midgard Umber [Rare]
- Venom - Space Knight [Epic]
- Venom - Anti-Venom [Rare]
- Winter Soldier - Revolution [Epic]
- Winter Soldier - Navy Trooper [Rare]

## [1.4.2] - 2026-05-15

### Added

- Devil Dinosaur
- Sort by closest to/farthest from rank up
- Sort by difficulty
- Show Costumes toggle
- Difficulty card background mode

### Changed

- Ability inputs in Creator no longer transform to uppercase

## [1.4.1] - 2026-05-10

### Added

- Supported Costumes list in Settings
- Some more Costumes

### Changed

- [README](./README.md) preview images

## [1.4.0] - 2026-05-09

### Added

- Costume customization
- One costume of each rarity with its icon for every Hero
- Rarity card background mode
- Option to disable hover images

### Changed

- Structure of [CREDITS](./CREDITS.md)

## [1.3.1] - 2026-05-05

### Changed

- Overhauled README

### Fixed

- Creator season prompt now accepts decimal values, eg. 5.5

## [1.3.0] - 2026-04-30

### Added

- Abilities editor and season field in Creator
- New, read-only modal when clicking the card body in Creator
- Role filters, size controls, search bar, and sort options in Creator
- Proficiency rank filter in Tracker
- More placeholder Hero images

### Changed

- Mobile browser navigation bar colors to the themes primary color
- Profile name, profile icon, and Tracker pop-up modal text color in Rivals theme

## [1.2.0] - 2026-04-27

### Added

- Card and icon size controls
- Icon picker for heroes with multiple icon variants (eg. Hulk, Cloak & Dagger, White Fox, etc.) in the proficiency modal
- Exclude state for Favorites and Created filter buttons. Each cycles through All → Only → Exclude
- None option for the Card Background setting

### Changed

- Improved mobile layout; hamburger menu and scaled down cards
- Mobile browser navigation bar color reflects the active theme
- Adjusted colors for Duelist and Strategist

### Fixed

- Switching to a non-Galacta or non-Rivals theme no longer requires a page reload to take effect
- Clearing data on a non-default theme no longer requires a page reload to revert to default

## [1.1.1] - 2026-04-26

### Added

- Site icon
- HTML meta tags
- GitHub Social Preview image
- New README banner

### Fixed

- Broken default hero icon path in tracker.js

## [1.1.0] - 2026-04-25

### Added

- Icon view mode for tracker
- Options to show/hide hero name and proficiency information

### Changed

- Icons in the proficiency modal

## [1.0.1] - 2026-04-25

### Added

- Symbiote and Rivals theme

### Changed

- Theme loading logic to add new themes more easily

## [1.0.0] - 2026-04-23

### Added

- Hero tracker with rank, level, and points
- Role, favorites, and custom hero filters with multi-select
- Sort by name, rank, season, and level-up distance
- Hero creator with placeholder appearances and tracker integration
- Settings with themes and card backgrounds
- localStorage persistence with export, import, and clear