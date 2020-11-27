# Hunger Games Simulator

This project is based on the [BrantSteele Simulator](http://brantsteele.net/hungergames/disclaimer.php).

Characters enter into an arena with defined Zones, and per-round, random Events happen to each Character which can do one of the many things listed in the Events page. Many Events can only happen when certain things occur (Character has an Item, Character is allied, etc. (see Events page)), so with each round the game gets more unique. Some Events may even trigger Events within themselves that have further requirements.

It is meant to be fully expandable, and everything not related to how the simulation works is written using [YAML](https://learnxinyminutes.com/docs/yaml/), which is a (relatively) readable markup language that's easy to create with.
