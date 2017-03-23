This page describes how to modify/configure available properties of Metamorph morphs.

## Basics

There are few properties that are available for configuration:

- Abilities (`abilities`, array) – allows to specify the abilities given morph will be able to use. You can list here few abilities from abilities list.
- Attack (`attack`, string) – allows to specify an attack this morph will have. You can specify only one attack.
- Action (`action`, string) – allows to specify an action this morph will have. You can specify only one action. 
- Health (`health`, number, by default is `20`) – allows to specify the player's maximum health while morphed into this morph.
- Speed (`speed`, number, by default is `0.1`) – allows to specify the player's speed while morphed into this morph. This option also affects FOV, unfortunately.
- Hostility (`hostile`, boolean, by default is `false`) – allows to specify whether hostile mobs will attack the player. If player attacks a hostile mob, they will fight back.
- First-person hand rendering (`hands`, boolean, by default `false`) – allows to specify whether to render hands in first person. The algorithm isn't optimal for finding hands, so this gives you ability to control whether you want to see hands.

By default, vanilla morphs have some default morph configuration in the mod. [Here](https://github.com/mchorse/metamorph/blob/master/src/main/resources/assets/metamorph/morphs.json) is the default morph configuration. Those values might change in the future.

To configure a morph, you'll need to add an entry of morph configuration in the file `morphs.json`, which is located in Metamorphs config folder (i.e. `.minecraft/config/metamorph`). `morphs.json` should have JSON map/object as a root element. By default, its content is an empty map element:

```json
{}
```

To add a morph configuration, you'll need first to look up morph name (Blacklisting Morphs page covers that up), insert the morph name as a key into map, and specify any properties you want to modify. 

For example, if you want to make wolf morph more OP by making him twice maximum health of player, fast as ocelot, be able to negate any fall damage and be able to shoot fireballs, you'll need to add this:

```json
{
    "Wolf": {
        "abilities": ["prevent_fall"],
        "action" "small_fireball",
        "health": 40,
        "speed": 0.15
    }
}
```

Or `minecraft:wolf` instead of `Wolf`, if you're using 1.11.2 build of Metamorph. 

## Ability, attack and action list

This section lists all possible abilities, attacks and actions available in Metamorph by default. Other mods might add new abilities, attacks and/or actions, but here are only list of actions available by default.