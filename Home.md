"Combat" is poetry. Gain inspiration from Sources. Minigame to go "off the dome" or "create" things not based in inspiration. Maybe the Sources are defined by the words in the environment around them. Every character gets their own set of "off the dome" words. They also get utility words.

# Important Questions

- How to address the MMO duplicate story problem where everyone hears the same story from the same old man? Address it at all? You can make the duplicate quests involve people who love to talk and/or entities that allow more repetition more like saying magic words at a location.

- Maybe at first just ship navigation, poetry mini-game, pulling sources from database to evaluate, and the ability to save your favorite poems to your user profile.

# Proof of Concept Features

- Mobile swiping controls for poem construction navigation

- Firebase saving of user profiles: character name, "dome" words, stored poems

- "Seeing" other PCs at locations? Detecting their presence through smell or other "leftovers" (tracks). "While you were here," / "As you were here" X passed through and [did something] / [said something]

- NPCs referring to speaking to other PCs?

# Core Features for First Launch

- Navigation system (Twine)

- Curiosity-based quests.

- Words relate to sources. You can evaluate a poem by seeing if it hits a subjective target for # words to "conjure" source as well as evaluating "dominant" source(s).

* * You should have sources as base level entry in database because:

* * * You have to pull all sources on each evaluation because your poem could relate to any of them (does this mean you can make a poem that relates to a source that you don't know? That's kinda cool
* * * That makes it easier to add player created poems as their own source.

- Only pull sources once or twice a day into local storage. This is okay because it would take a while for player submitted poems to proliferate. 

- Default response from speaking entities: "reminds me of..." and list sources (that they know?).

- Sources actually give an array of words to use -- some people need more words from the source to "get" the allusion. You can keep going and write arbitrarily long poems, but some people don't like that.

- allusion score increased if you use terms in close proximity?

- made up words/portmanteaus

- Sufficient Source dependency inversion to create new ways of evaluating Sources later

- Source view menu

- At a certain time each day, some slice (or all?) of the playerbase is pitted against the raid boss.

## Source metrics 
(how to code so that you can easily add more metrics later)

 - "speed"
 - warm/cool
- spirits affiliations (positive/negative)
- lore affiliations (positive/negative)

## Source properties

- text
- author
- date composed
- spirit affiliations
- lore affiliations
- geographic affiliations

# Core Features within 3 Patches

- Sources can be characters, ideas, locations, anything

- An event/Source that is only available at a certain time of day

- You can recite poems anywhere to various effects.

- The more poems you write & recite, the more you can remember.

- Sources that you can dive more deeply into -- find more ways of referencing them if you are very familiar, but not everyone gets it.

- Poems can get added to the canon for certain achievements and you can reference them as a Source.

- Incorporate previously aesthetic-seeming details into gameplay/quests.

- Different achievement levels for quests/raids/etc.

- Sources that can only be claimed by the first X visitors (requires Firebase support to track)

- Make it so that Mainline Story Quest and raid starts everyone from 0 but then they regain their powers to do the super raid.

- Tasks that give (permanent?) bonuses. Use source words outside the source.

# Potential Features

- extra source words or other bonus if you can guess real world location/person/etc the source is based on

- "Consumable" Sources -- esp to help new players be relevant. Add to old areas.

# Loose Notes

Add new content to old sections as secrets.

# Deprecated Notes

At a certain point the encounter "locks" and whatever FX the boss was threatening take hold. Reactions can respond to a scale of "intensity" levels (aggression, attack) as well as subcategorizations such as "fire" or "physical". Combat is a decoupled system that puts objects on the stack for other folks to ingest with their functions. hat is the wordle element contrasted with progression element? Some kind of linguistic system where you can click any word to "adopt" it into your Gambit and there are a ton of base calculations it can do.

Non-combat combat? "Narrative parsing" of prose to auto-generate Gambits?
