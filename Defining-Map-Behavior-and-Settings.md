With your map built and prepared, you need to define its behavior by defining teams, spawn points, kits, etc.. This guide will help explain how each of these systems are configured in the map's `agm.yml` file.

A working knowledge of [YAML](https://en.wikipedia.org/wiki/YAML) will be very beneficial, and you should run your YAML through [a validator](http://www.yamllint.com/) to make sure it doesn't explode.


Teams
-----

In the example below, a `teams` block is defined with two teams that have the identifiers "pirates" and "ninjas." (This identifier is capitalized and displayed to players in-game.) Each team has a series of fields that define things like the team color.

The `spectator` team is automatically added by AthenaGM and should not be manually configured here. 

```
teams:
  pirates:
    color: red
    kit: pirates
    size: 10
  ninjas:
    color: blue
    kit: ninjas
    size: 10
```

| Field | Description | Values |
| ------| ----------- | ------ |
| color | The team color. This is used for name tags/etc. | aqua, black, blue, dark_aqua, dark_blue, dark_gray, dark_green, dark_purple, dark_red, gold, gray, green, light_purple, red, white, yellow |
| kit | The identifier of the kit this team will receive when spawning. | See the "kits" section for information on setting up kits. |
| size | The maximum number of players this team will hold. | An integer greater than zero. | 


Spawn Points
------------

When a player spawns, the plugin chooses a spawn point at random, to avoid camping. You can set as many or as few per team as you wish. (They could be scattered in the open, or a lesser number in a safe zone the enemy team can't enter.)

Specifying a team of `spectator` is how you set spawn points for spectator mode.

```
spawn_points:
  - team: spectator
    point: "-19,88,-27"
    yaw: 0
  - team: pirates
    point: "-35,72,-35"
    yaw: -45
  - team: pirates
    point: "-35,72,-3"
    yaw: -145
  - team: ninjas
    point: "-3,72,-3"
    yaw: -125
  - team: ninjas
    point: "-3,72,-35"
    yaw: 45
```

| Field | Description | Values |
| ------| ----------- | ------ |
| team | The ID of the team that this spawn point will be assigned to. | See the "teams" section for more information on setting up teams. |
| point | The coordinates where the player will be spawned. | A quoted "vector string" consisting of three positive or negative integers separated by commas. e.g. `"0,65,0"` or   `"12,65,-12"` |
| yaw | The direction the camera is facing. | A positive or negative integer describing the camera yaw in degrees. |


Kits
----

On respawn, you have the option of giving players predefined "kits" containing a list of items. This is great for fast-paced minigames like a king-of-the-hill where you want to get right back into the action, but less so for something like Skywars, where players are more likely to get the bulk of their gear from chests in the world. (Though that's not to say you wouldn't want to give a player something basic!)

Kits have *inheritance*. This means if players on different teams may have slightly different kits (e.g. team-colored leather armor) you can define your "pirate" and "ninja" kits with different armor, and have them both inherit a "base" kit that has the common items.

Here's a sample kit configuration:

```
kits:
  base:
    items:
      - slot: 0
        material: stone_sword
        quantity: 1
        drop: false
        enchantments:
          - name: damage_all
            level: 1
      - slot: 1
        material: bow
        quantity: 1
        drop: false
        enchantments:
          - name: arrow_infinite
            level: 1
      - slot: 8
        material: baked_potato
        name: Taters
        lore: "What's taters, precious?|What's taters, eh?"
        quantity: 32
      - slot: 7
        material: arrow
        quantity: 1
        drop: false
      - slot: 6
        material: potion
        quantity: 1
        drop: false
        potion:
          type: poison
          upgraded: false
          extended: true
  pirates:
    inherit: base
    items:
      - slot: 39 # helmet slot
        material: leather_helmet
        quantity: 1
        drop: false
        color: red
      - slot: 38 # chest slot
        material: leather_chestplate
        quantity: 1
        drop: false
        color: red
  ninjas:
    inherit: base
    items:
      - slot: 39 # helmet slot
        material: leather_helmet
        quantity: 1
        drop: false
        color: blue
      - slot: 38 # chest slot
        material: leather_chestplate
        quantity: 1
        drop: false
        color: blue
```

As you probably noticed, kits are one of the more complex features found in the map configuration. It's not so hard to break down though, if you're familiar with YAML. Each kit has a declaration under the `kits` heading, where the identifier is defined, an optional kit identifier to inherit is specified, and then the items are listed.

Each item has a multitude of fields that can be specified, though not all of them are compatible in Minecraft obviously. e.g. you can't specify potion data on a sword.

| Field | Description | Values |
| ------| ----------- | ------ |
| slot | The inventory slot the item will be placed in. | An integer. |
| material | The type of item to give. | A Bukkit [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) name. e.g. `diamond_sword` |
| quantity | How many of the item to put in the stack. | An integer from 1 to 64. |
| drop | Whether this item stack should drop on player death or not. | true or false |
| color | The color of this item, in cases such as dyed leather armor. | aqua, black, blue, fuchsia, gray, green, lime, maroon, navy, olive, orange, purple, red, silver, teal, white, yellow |
| name | Set the visible name of the item. Supports [formatting codes](minecraft.gamepedia.com/Formatting_codes) with the & token. | e.g. `Sword of &2Awesomeness` |
| lore | Set lore lines on the item. Splits lines on the pipe symbol. | `What's taters, precious?|What's taters, eh?` |

If the `material` field is set to `potion`, `splash_potion` or `lingering_potion`, you may apply a potion field in this form:

```
- slot: 6
  material: potion
  quantity: 1
  drop: false
  potion:
    type: poison
    upgraded: false
    extended: true
```

| Field | Description | Values |
| ------| ----------- | ------ |
| type | The type of potion. | fire_resistance, instant_damage, instant_heal, invisibility, jump, night_vision, poison, regen, slowness, speed, strength, water, water_breathing, weakness. (Bukkit [PotionType](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionType.html) enum.) |
| upgraded | Whether this potion is an upgraded level-two potion. A potion can only be upgraded *or* extended, not both. | `true` or `false` |
| extended | Whether this potion has an extended duration or not. A potion can only be upgraded *or* extended, not both. | `true` or `false` |


Regions
-------

The Region system is AthenaGM's versatile system of protections and other features. Much like WorldGuard, but tied to the map config and dynamically loaded with the map.

One important concept to be aware of when setting up Regions is the "Vector String." For compactness, Region definitions read coordinates from a quoted string of three comma-separated numbers. e.g. `"-40, 99, -40"`. You'll use this frequently for setting the start and end coordinates of the cuboid definition.

Every region is a cuboid, with a *start* and an *end* point that define two opposing corners of the cube. (If you've ever used WorldGuard before, you'll be right at home.) With those set, you then specify *flags* that define the behavior of the region. Boolean flags that are not specifically defined default to a value of `true`. 

```
regions:
  example:
    start: "-40, 99, -40"
    end: "2, 65, 2"
    flags:
      build: true
      destroy: false
      exit: false
  test:
    start: "-16,72,-22"
    end: "-22, 77, -16"
    flags:
      destroy: true
      interact: false
      fire_spread: false
  velocity:
    start: "-14, 73, -17"
    end: "-14, 76, -17"
    flags:
      velocity: 1.3
```

| Field | Description | Values |
| ------| ----------- | ------ |
| build | Whether the player can place blocks in this region. Also prevents liquids from flowing into this region from outside it. | Boolean (true or false) |
| destroy | Whether the player can destroy blocks in this region. Also blocks bucket filling,  explosion block damage. | Boolean |
| interact | Whether the player is allowed to interact with blocks (buttons, levers doors, etc) or entities. | Boolean |
| entry | Whether the player is allowed to enter this region. If false, they will be bounced back when they attempt to walk inside. | Boolean |
| exit | Whether the player is allowed to exit this region. If false, they will be bounced back when they attempt exit the border. | Boolean |
| melt | Whether ice will melt. | Boolean |
| vine_spread | Whether vines will spread. | Boolean |
| leaf_decay | Whether leaves will decay. | Boolean |
| fire_spread | Whether fire will spread. | Boolean |
| team_restricted | Specify a team that will have exclusive access to this region, causing players on other teams to be bounced back on attempted entry. This is useful for team bases. | ID of a team |
| entry_hail | A message displayed to the player on region entry. | String value. Accepts formatting codes with the & token. |
| exit_hail | A message displayed to the player on region exit. | String value. Accepts formatting codes with the & token. |
| teleport | On region entry, teleport the player to defined coordinates with accompanying enderman sound effect. | Vector String |
| velocity | Multiply the player's velocity on entry, applying a vertical boost as well. | Floating point value. e.g. `1.3` |
| time_lock | Lock players' time of day to a certain time. | Integer [in ticks](http://minecraft.gamepedia.com/Day-night_cycle#24-hour_Minecraft_day), e.g. 18000 |

Note: Region priority is handled top-to-bottom, with later regions' flags taking precedence over earlier ones. So if you had a large region with `build: false` disallowing building, you could make a smaller one physically inside it and set `build: true` to override it...as long as the smaller region is defined lower in the list.


World Border
------------

The world border module can optionally be used to automatically set the size of the [vanilla world border.](http://minecraft.gamepedia.com/World_border) This probably won't be too necessary for most maps, as you can't get very far in a void world, and chunks won't generate anyway...but conceivably it could be useful for some game modes.

```
world_border:
  center_x: -19
  center_y: -19
  radius: 100
```

| Field | Description | Values |
| ------| ----------- | ------ |
| center_x | The X coordinate of the radius center. | Positive or negative integer. |
| center_y | The Y coordinate of the radius center. | Positive or negative integer. |
| radius | Radius from the center coordinate to set the world border | Positive integer. |