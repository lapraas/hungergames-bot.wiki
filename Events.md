# The basis of the game is the Event.
Events are created using YAML, which operates with key/value entries like a dictionary. All Events have a unique [name](#Event-name), a [chance](#Chance) value, a set of Character [Requirements](#Requirements), a [text](#Text) result, and an optional set of per-Character [Results](#Results). Each event uses placeholder names (OKA shorthands) to reference a Character or Item which has been matched to them.

For each Character, the game will go through each of its Events and perform the Event's [Requirements](#Requirements) first on that Character, then on other Characters if necessary. It collects each Event whose [Requirements](#Requirements) have been met, then selects one at random (based on [chance](#Chance)) to perform, and each of that Event's [Results](#Results) are done to the Characters which it has matched. The performed Event also gives a [flavor text](#Text).

At its most basic, an event looks like this:
```yaml
# event name
hello world:
  chance: common
  checks:
    #empty requirement here
    main:
  # text result (| makes multiline strings possible in YAML)
  text: | # replacements, using @ and a shorthand
    @main says "Hello world!" to a supposedly invisible camera. Thanks for the help, @main!
```

# Event name
An event's name must be unique. It can contain all characters except commas, and is used mainly for debugging purposes (such as triggering an event by hand).

In YAML, it serves as the key which gives the rest of the Event's data. Everything associated with the Event will be entabbed below the Event name.

# Chance
The first thing an Event needs is a `chance` entry. This is one of a few specific string values, listed below:
| string   | value |
|----------|-------|
| common   | 30    |
| uncommon | 20    |
| rare     | 14    |
| rarer    | 10    |
| mythic   | 5     |
| secret   | 3     |
| shiny    | 1     |

The higher an Event's Chance, the more likely it is to trigger if it's matched. More values may be added to this list.

# Requirements
An Event's Requirements are a series of entries under the `req` key.

Each entry into the Requirements part of the Event will match a new Character. An entry key must be alphanumeric (including underscores) and can later reference the matched Character when the Event triggers (in [text](#Text) or [Results](#Results)). It should be noted that keys starting with numbers will be parsed as numbers by YAML, so it's necessary to surround the key in text if it is to be used correctly.

The value for each entry is a comma-separated list of [Checks](#Checks). These [Checks](#Checks) tell the Event whether or not a given Character can be matched.

The first entry is always for the Main Character. By default, it performs an [Alive check](#Alive).

Any further entries match another Character. By default, these perform an [Alive check](#Alive), as well as [Distance check](#Distance) with the Main Character's shorthand as its argument.

## Checks
| Name                          |
|-------------------------------|
| [Alive](#Alive)               |
| [Alone](#Alone)               |
| [Create](#Create)             |
| [Distance](#Distance)         |
| [Item](#Item)                 |
| [Limit](#Limit)               |
| [Location](#Location)         |
| [Relationship](#Relationship) |
| [Tag](#Tag-check)             |
| [Trove](#Trove)               |

### Alive
Alive checks start with one of either `alive` or `dead`.

`alive` will only match Characters who are alive.

`dead` will only match Characters who are dead.

The only use for this check would be to override the default `alive` check.

### Alone
Alone checks start with one of either `alone` or `allied`.

`alone` will only match Characters who are not in an alliance.

`allied` will only match Characters who are in an alliance.

### Create
Create checks start with one of either `create` or `createeq`, and include a shorthand for the created Item, and a space-separated list of tags. This "checks" is more of a setup for Effects, because Items cannot be created in Effects, only given.

`create` will put a random Item with all of the given tags into the shorthand.

`createeq` will put an Item with a specific name into the shorthand.

The shorthand is used in text replacement and Effects to refer to the created Item.

For instance, `create foodItem food` will create a random nonsecret Item that has the tag "food" and store it in `foodItem` for later reference. `create item ANY` will create a random nonsecret Item.

### Distance
Distance checks start with one of either `nearby` or `anydistance`, and may include a target, which is a shorthand for a previously-matched Character.

`nearby` will only match Characters who are in the same Zone as the target.

`anydistance` will match any Character.

The only use for this check is to override the default `nearby main` check (with `main` as the Main Character), so that an Event will match any Character.

### Item
Item checks start with one of either `item` or `itemeq`, and include a shorthand for a matched Item, and a space-separated list of tags.

`item` will only match Characters who have an Item that has all of the given tags. If one of the given tags is ANY, all Items match.

`itemeq` will only match Characters who have an Item whose name matches the first tag.

The shorthand is used in text replacement and Results to refer to the matched Item.

For instance, `item foodItem food` will only match Characters who have any nonsecret Item with the "food" tag, and one of those Items will be stored as `foodItem` for later reference if so. `item item ANY` will match any nonsecret Item and store it as `item` for later reference.

### Limit
Limit checks start with `limit`, and include the limit type (`total` or `perchar`), and a count.

`limit total` will only allow the Event to match Characters if *the total number of times it has triggered* is less than or equal to the count.
`limit perchar` will only allow the Event to match a Character if *the number of times it has triggered with the Character as the Main Character* is less than or equal to the count (regardless of whether or not the check is on the Main Character's entry).

For instance, `limit perchar 1` would make it so that an Event can only trigger once per Character, and `limit total 1` would make it so that the Event can only trigger once in total.

### Location
Location checks start with `in`, and include the name of a location.

They will only match Characters who are inside of a zone with the given name.

For instance, `in Center` will only match Characters who are in a Zone with the name "Center".

### Relationship
Relationship checks start with one of either `ally` or `enemy`, and include a target for the relationship, which is a shorthand for a previously-matched Character. These checks can only be used after the Main Character has been matched.

`ally` will only match Characters who are allied with the target Character.

`enemy` will only match Characters who are not allied with the target Character.

For instance, `ally main` will only match Characters who are allies of the Character referenced by `main`.

### Tag (check)
Tag checks start with `tag`, and include the name of the tag to be matched.

They will only match Characters who have the given tag.

For instance, `tag running` will only match Characters who have the "running" tag.

### Trove
Trove checks start with `takefrom`, and include the name of a Trove to check, followed by a new Item shorthand.

The Event will only be allowed to match a Character if the target Trove still has Items within it. If it does, a random Item from the Trove is put into the given shorthand.

# Text
When an Event triggers, it always has a flavor blurb that explains what the Event does to the matched Characters / Items. This goes under the `text` key of the Event. It replaces any word starting with `@` or `&` with the name of a Character or Item, respectively.

For each example, `main` has matched to a female Character named "Orial" and `item` has matched to an Item with the name "steak".

`@main says "Hello, world!" to an invisible camera.` -> **"Orial says "Hello, world!" to an invisible camera."**

Often, a pronoun or article is needed for the text to make sense, and adding a "tag" before the `@` or `&` will accomplish this.

Character pronoun replacements have the tags `they` (subjective), `them` (objective), `their` (posessive), `theirs` (possessive pronoun), or `themself` (reflexive).

`@main gets hungry and eats their@main &food.` -> **"Orial gets hungry and eats her steak."**

An Item article replacement simply uses `a`, and includes the Item's name in the replacement (unlike a pronoun replacement).

`@main gets slapped with a@item.` -> **"Orial gets slapped with a steak."**

Sometimes, a verb needs to be conjugated for plurality (as in the difference between "she stops" and "they stop", only the first of which needs an "s"), and this can be done by using the verb as the tag thanks to Jaraco's Inflect module.

`All of a sudden, a&item appears in front of @main. They@main pick@main it up without asking any questions.` -> **"All of a sudden, a steak appears in front of Orial. She picks it up without asking any questions."**

# Results
An Event's Results are a series of entries under the `res` key.

Each key for an Event's results is the shorthand name for a Character matched by the Event's [Requirements](#Requirements). Each value is a comma-separated list of effects, which alter the state of a Character when the Event triggers. The order of these entries does not matter.

## Effects
| Name                |
|---------------------|
| [Ally](#Ally)       |
| [Consume](#Consume) |
| [Give](#Give)       |
| [Kill](#Kill)       |
| [Leave](#Leave)     |
| [Move](#Move)       |
| [Tag](#Tag-effect)  |
| [Untag](#Untag)     |

### Ally
Ally effects start with `ally` and include the shorthand name of another Character.

If both the matched Character and the other Character are alone, they will form an alliance with each other.

If the matched Character is already in an alliance, the other Character will leave their alliance if they're in one and join the matched Character's.

If the other Character is already in an alliance and the matched Character is alone, the matched Character will join the other Character's alliance.

For example, `ally main` would put the matched Character and the Character stored in `main` onto the same alliance.

### Consume
Consume effects start with `consume` and include the shorthand name of an Item matched/created in the Checks.

The matched Character will have the Item removed from their inventory.

For example, `consume foodItem` will consume the Item put into `foodItem` by an [Item check](#Item) (or a [Create check](#Create), but that would be pointless).

### Give
Give effects start with `give` and include the shorthand name of an Item matched/created in the Checks.

The matched Character will have a copy of the Item put into their inventory.

For example, `give foodItem` will give the Item put into `foodItem` by a [Create check](#Create) or an [Item check](#Item).

### Kill
Kill effects start with `kill`.

The matched Character will be killed.

### Leave
Leave effects start with `leave`.

The matched Character will leave the alliance they're currently in.

### Move
Move effects start with `move` and may include the name of a Zone.

If a Zone name is given, the matched Character will be moved into that Zone.

Otherwise, the matched Character will be moved to a random Zone connected to the one they are currently in.

For example, `move Tidepools` would put the matched Character into a Zone with the name "Tidepools".

### Tag (effect)
Tag effects start with `tag` and include a name of a tag.

The matched Character will be given a tag with that name.

For example, `tag running` will give the matched Character the "running" tag.

### Revive
Revive effects start with `revive`.

The matched Character will be brought back to life.

### Untag
Untag effects start with `untag` and include a name of a tag.

The matched Character will have the tag with that name removed from them.

For example, `untag running` will remove a Character's "running" tag. It only works if there has been a [Tag check](#Tag-check) for the "running" tag.

# Examples
Examples of Events can be found in the #yaml-dump channel in the Discord. If this guide hasn't answered a question about Events or needs to be clearer, please let lapras#0594 know.
