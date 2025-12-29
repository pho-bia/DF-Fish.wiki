# Fish Probability
A fish's **weight** will be what is written in the code and the **probability** is the calculated percentage

|Fish Name|fish_tag|Probability (%)|Weight (int)|
|:--|:--|:---:|:---:|
|Tropical Fish|`tropical_fish`|11.519|5000|
|Pufferfish|`pufferfish`|11.519|5000|
|Raw Cod|`raw_cod`|11.519|5000|
|Raw Salmon|`raw_salmon`|11.519|5000|
|Cooked Cod|`cooked_cod`|5.759|2500|
|Cooked Salmon|`cooked_salmon`|5.759|2500|
|Salmon Spawn Egg|`salmon_spawn_egg`|1.958|850|
|Cod Spawn Egg|`cod_spawn_egg`|1.958|850|
|Tropical Fish Spawn Egg|`tropical_fish_spawn_egg`|1.958|850|
|Pufferfish Spawn Egg|`pufferfish_spawn_egg`|1.958|850|
|Tadpole|`tadpole`|1.958|850|
|Silverfish|`silverfish`|1.958|850|
|Bucket of Cod|`bucket_of_ocd`|1.958|850|
|Fish with a Cool XXX|`fish_with_a_cool_cloth`|0.806|350*|
|Magic Fish|`magic_fish`|0.057|25|
|Rod Fish|`rod_fish`|0.806|350|
|Crawfish|`crawfish`|0.921|400|
|Blue Crawfish|`blue_crawfish`|0.921|400|
|White Crawfish|`white_crawfish`|0.921|400|
|Curse of Craw|`curse_of_craw`|0.115|50|
|Flying Fish|`flying_fish`|0.806|350|
|Glow Squid|`glow_squid`|1.958|850|
|Catfish|`catfish`|0.691|300|
|Ocelotfish|`ocelotfish`|0.691|300|
|:3 of craw|`colon_three_of_craw`|0.002|1|
|Dolphin|`dolphin`|0.23|100|
|Dogfish "shark"|`dogfish_shark`|0.345|150|
|Squid|`squid`|1.036|450|
|Guardian|`guardian`|0.46|200|
|Phantom|`phantom`|0.806|350|
|Foxfish|`foxfish`|0.806|350|
|Elder Guardian|`elder_guardian`|0.46|200|
|Frogfish|`frogfish`|0.115|50|
|Parrotfish|`parrotfish`|0.46|200|
|Cowfish fish|`cowfish_fish`|0.691|300|
|Ghoti|`ghoti`|0.009|4|
|Creeperfish|`creeperfish`|0.921|400|
|Creeper|`creeper`|0.921|400|
|Ember Tetra|`ember_tetra`|0.921|400|
|Gold Fish|`gold_fish`|0.921|400|
|Iron Fish|`iron_fish`|0.921|400|
|String Fish|`string_fish`|0.575|250|
|Stickbug|`stickbug`|0.115|50|
|Stickfish|`stickfish`|0.575|250|
|Heavy Core|`heavy_core`|0.011|5|
|Heart of the Sea|`heart_of_the_sea`|0.004|2|
|Stonefish|`stonefish`|0.002|1|
|Rabbit's Spine Foot|`rabbits_spine_foot`|0.575|250|
|Leech|`leech`|0.575|250|
|Glow Worm|`glow_worm`|0.575|250|
|Archerfish|`archerfish`|1.151|500|
|Bucket of Axolotl|`bucket_of_axolotl`|1.382|600|
|Lava Bucket|`lava_bucket`|0.046|20|
|Tiny Fish Bowl|`tiny_fish_bowl`|0.027|12|
|Flint and Steel|`flint_and_steel`|0.016|7|
|Alice into the Looking Glass.|`alice_into_the_looking_glass`|0.018|8|
|Magma Fish|`magma_fish`|0.115|50|
|Sea Bass|`sea_bass`|0.034|15|
|Carrotfish|`carrotfish`|0.23|100|
|Golden Carrotfish|`golden_carrotfish`|0.23|100|
|DiamondFish|`diamond_fish`|0.013|6|
|Arrowfish|`arrowfish`|1.151|500|
|Magikarp|`magikarp`|0.46|200|
|Grey Ghast|`grey_ghast`|0.46|200|
|Chicken Fish|`chicken_fish`|0.46|200|
|Nautilus Shell|`nautilus_shell`|0.46|200|
|Lava Chicken Music Disc|`lava_chicken_music_disc`|0.057|25|
|Tiny Blobfish|`tiny_blobfish`|0.004|2|
|Fishstick|`fishstick`|0.575|250|
|Elder Guardians|`elder_guardian_2`|0.046|20|

\* All `fish_with_a_cool_cloth` are the same item and have a "sub-probability"

All probabilities above are rounded to the second significant figure (typically the hundredths place)

## Tag: `fish_with_a_cool_cloth`
| Fish Name | Chance Range | "Sub-Probability" (%) |
| :---:     | :---:        | :---:       |
| Fish with a Cool Pair of Boots | 0 - 41 | 40 |
| Fish with a Cool Hat | 40 - 66 | 25 |
| Fish with a Cool Pair of Pants | 65 - 86 | 20 |
| Fish with a Cool Shirt | 85 - 101 | 15 |

There is a 0.1% chance that your "fish with a cool cloth" glows.


# Rarity Titles

Below are the four base titles. They don't do much on their own, but they are the basis of getting the other following titles: **Average Cod Average Cod**, **Long One! Long One!**, **Delicious Delicious**, **SWIMMING SWIMMING**, **Unlucky**, **Rancid**, **Pristine**, **Just Ruined**, **Dime**, and **Unrecognizable**.

Each of these have special conditions to be collected. For example: "Double Titles", the titles that have their name repeated twice, require the `Weight` and `Cost` of the fish to be the same number.

| Title Group | Conditiion |
| :-- | :--- |
| "Double Titles" | `weight` == `cost` |
| **Unlucky** | `weight` == 0 OR `cost` == 0 |
| **Rancid** | `weight` == `cost` == 0 |
| **Pristine** | `rand(1000)` == 1 |
| **Just Ruined** | `weight` == `cost` == 0 AND from pristine |
| **Dime** | from "Double Titles" AND from pristine |
| **Unrecognizable** | from pristine AND `rand(1000)` == 1 |

**Unrecognizable** is a 1 in 1,000,000 rarity, needs to roll 1 in 1000 from pristine and 1 in 1000 again, with a custom fish to go with it called "Mess Pile" and comes with a custom weight and cost range of `250 - 1000`

## Probability Table
| Title | Weight | Probability(%) | Fish Weight Range | Fish Cost Range |
| :--   | :---:  | :---:          | :---:             | :---:           |
| Average Cod | 150 | 53.58 | 0 - 20 | 0 - 20 |
| Long One! | 90 | 32.14 | 10 - 40 | 10 - 40 |
| Delicious | 30 | 10.71 | 20 - 60 | 20 - 60 |
| SWIMMING | 10 | 3.57 | 30 - 80 | 30 - 80 |