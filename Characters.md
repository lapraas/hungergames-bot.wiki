# Characters
A Character is a sort of acting entity in the game. Events will take Characters and modify certain things about them per round.

As YAML, Characters have a name as their key and a two-length list of strings. The first string is their pronouns, which can be one of the presets "nonbinary", "male", or "female", or a space-separated list of 5 pronouns and whether or not the Character should use third-person singular when conjugating verbs. The second string is a link to an image portrait of the Character.

The order for the pronouns is as such: subjective (they/he/she), objective (them/him/her), posessive (their/his/her), possessive pronoun (theirs/his/hers), and reflexive (themself/himself/herself). These pronouns are used as replacements for Event text results. The final element of the pronouns string can be anything, but "0" or "False" will mean that verbs relating to the Character will be conjugated with an s ("he/she runs" rather than "they run").

The second string can be blank or anything that isn't a link, and the Character will not have an image portrait.

In-game, a Character has an inventory (list of Items), a list of tags (list of strings), a location (Zone), and an an alliance (list of Characters). Each of these attributes get modified and checked by Events.
