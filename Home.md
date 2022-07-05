"Combat" is poetry. Gain inspiration from Sources. Minigame to go "off the dome" or "create" things not based in inspiration. Maybe the Sources are defined by the words in the environment around them. Every character gets their own set of "off the dome" words. They also get utility words.

# Important Questions

# Design Principles

- The "daily puzzle" is always in the courtyard. The courtyard sources change each patch based on season, characters, events, etc. There is someone there that you can impress. The courtyard is also the raidboss location? There could be a person in the courtyard who is more of a traditional puzzle (looking for quantifiable things, gives you feedback like "that was your best try yet" or "that was better than the last one") and one who is more of a lore/word expansion puzzle. The trad puzzle could even ask you to imitate the style of other players for hard days.

- Sources can be characters, ideas, locations, anything

- made up words/portmanteaus in sources to make some entries more unique

- Make the duplicate quests involve people who love to talk and/or entities that allow more repetition more like saying magic words at a location.

- Curiosity-based quests.

# Proof of Concept Features

# Core Features for First Launch

- Navigation system (Twine)

- Words relate to sources. You can evaluate a poem by seeing if it hits a subjective target for # words to "conjure" source as well as evaluating "dominant" source(s).

* * You should have sources as base level entry in database because:

* * * You have to pull all sources on each evaluation because your poem could relate to any of them (does this mean you can make a poem that relates to a source that you don't know? That's kinda cool
* * * That makes it easier to add player created poems as their own source.

- Sources actually give an array of words to use -- some people need more words from the source to "get" the allusion. You can keep going and write arbitrarily long poems, but some people don't like that.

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

# Potential Future Bugs

- a poem grid effect that adds more words to the empty grid spaces for the possibility of longer poems.

- what if number of memorizable poems changes during session? will you be able to retreieve more with firebase/GetUserPoems?

- what about private sources or making sure that you only iterate over "available" sources?

# Core Features within 3 Patches

- Yselda has a memory of poems and will find one that matches the most words that you used and quote it back to you so it feels like you are riffing off of each other.

- Create a character to indicate reserved replacement patterns like {{$keywords}}

- Character portraits for dialogue?

- Scroll bar for minimized poem output tray -- will need to dynamically adjust height. If you add a scroll bar now it won't register that it needs to scroll because there is "plenty of room" off screen

- Poems that you hear other players recite since your last login are sources.

- Poem titles

- Some kind of animation or visual effect when composing poems. Fontsize transition animation

- Waking up (logging in) is a special source

- You can have a special pet that is just yours that you can recite poems to. It develops a preference over time for familiar words.

- Every non-default word from memorized poems are added as words that can appear in poem grid (but not too high frequency so you don't feel like you're just recycling memorized phrases)

- "MultiDiv" content (content that automatically adds other content to poem grid like "[" and "]") -- code for this already exists, just needs to be fixed.

- Certain style of poem/source/words that are divinatory and give big tips for people who don't/can't figure things out 

- Different achievement levels for quests/raids/MSQs etc. 

- NPCs referring to speaking to other PCs?

- An event/Source that is only available at a certain time of day

- You can recite poems anywhere to various effects.

- The more poems you write & recite, the more you can remember.

- Sources that you can dive more deeply into -- find more ways of referencing them if you are very familiar, but not everyone gets it.

- Poems can get added to the canon for certain achievements and you can reference them as a Source.

- Incorporate previously aesthetic-seeming details into gameplay/quests.

- Sources that can only be claimed by the first X visitors (requires Firebase support to track)

- Make it so that Mainline Story Quest and raid starts everyone from 0 but then they regain their powers to do the super raid.

- Tasks that give (permanent?) bonuses. Use source words outside the source. Manipulate creator grid to give more control. 

- Slams with PC/NPC audiences and contestants.

# Potential Features

- custom _TextIncludeSectionsLabeled in AppendCharacterResponsesFlow/ParseNavigation, etc.

- source that pulls from IMDb movie summaries

- extra source words or other bonus if you can guess real world location/person/etc the source is based on

- "Consumable" Sources -- esp to help new players be relevant. Add to old areas.

# Loose Notes

Add new content to old sections as secrets.

# Deprecated Notes

At a certain point the encounter "locks" and whatever FX the boss was threatening take hold. Reactions can respond to a scale of "intensity" levels (aggression, attack) as well as subcategorizations such as "fire" or "physical". Combat is a decoupled system that puts objects on the stack for other folks to ingest with their functions. hat is the wordle element contrasted with progression element? Some kind of linguistic system where you can click any word to "adopt" it into your Gambit and there are a ton of base calculations it can do.

Non-combat combat? "Narrative parsing" of prose to auto-generate Gambits?
