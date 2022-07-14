# Design Principles

- The "daily puzzle" is always in the courtyard. The courtyard sources change each patch based on season, characters, events, etc. There is someone there that you can impress. The courtyard is also the raidboss location? There could be a person in the courtyard who is more of a traditional puzzle (looking for quantifiable things, gives you feedback like "that was your best try yet" or "that was better than the last one") and one who is more of a lore/word expansion puzzle. The trad puzzle could even ask you to imitate the style of other players for hard days.

- Sources can be characters, ideas, locations, anything

- made up words/portmanteaus in sources to make some entries more unique

- Make the duplicate quests involve people who love to talk and/or entities that allow more repetition more like saying magic words at a location.

- Curiosity-based quests.

# Potential Future Bugs

- exception list for poemFXConditions/PoemLength must be manually updated

- what about private sources or making sure that you only iterate over "available" sources?

# Backend Features

- create "test" sections for each part of database and write function to copy stuff from test to main and vice versa.

- what if memorized poems could gain their own properties the more you recite them and as they spread and gain some kind of effect (either in general or within slams etc). Like maybe there is a pattern to what kinds of poems cast the spell "unlock doors" so everyone can have an "unlock doors" spell that is different than everyone else's. Poems could also gain XP for different attributes based on situations you use them in to give them more nuance. So maybe there is a basic requirement for a "fire" spell so that it makes some degree of sense, but then if you use it in situations where it gains "lightning" XP it can be a fire/lightning spell. Player could also gain confidence in poem as poem property. You could also alchemically combine poems to combine their effects.

- Ability: summon a specific word or a random word from a specific source. Or refill up to X squares with random words from chosen source.

- Put all character preferences in a doc with a big comment at the top so that you remember to add a patch note if a character's preference schema changes.

- Some kind of very basic "machine learning" for poem preferences. Maybe even just that characters prefer words that uniquely get used with them vs more general words that get used with everyone (crowdsource their preference - whatever the players project onto them).

- These two things should just be handled by html spans, etc. way easier than using REGEX

-- Create a character to indicate reserved replacement patterns like {{$keywords}}

-- custom _TextIncludeSectionsLabeled in AppendCharacterResponsesFlow/ParseNavigation, etc.

- highlight divs as they are appended

- add word groups arrays so that you could evaluate if a word is "earthy" or "warm", etc.

- echo cliffs: hear echoes of.poems recited there

- can you make it so certain external hyperlinks drop you different places in the world? (like sharing a special hyperlink with friends that take them to a passage that can't be accessed from outside that external hyperlink?)

- you try to yell into the void and match the composition of words in the collection of poems there while also altering it.

- Match or complement a certain players poem.

- Character portraits for dialogue?

- Every non-default word from memorized poems are added as words that can appear in poem grid (but not too high frequency so you don't feel like you're just recycling memorized phrases)

- "MultiDiv" content (content that automatically adds other content to poem grid like "[" and "]") -- code for this already exists, just needs to be fixed.

- Certain style of poem/source/words that are divinatory and give big tips for people who don't/can't figure things out 

- Scroll bar for minimized poem output tray -- will need to dynamically adjust height. If you add a scroll bar now it won't register that it needs to scroll because there is "plenty of room" off screen

- An event/Source that is only available at a certain time of day

- You can recite poems anywhere to various effects.

- The more poems you write & recite, the more you can remember.

- Sources that you can dive more deeply into -- find more ways of referencing them if you are very familiar, but not everyone gets it.

- Incorporate previously aesthetic-seeming details into gameplay/quests.

- Sources that can only be claimed by the first X visitors (requires Firebase support to track)

- Tasks that give (permanent?) bonuses. Use source words outside the source. Manipulate creator grid to give more control. 

- Slams with PC/NPC audiences and contestants.

- source that pulls from IMDb movie summaries

# Loose Notes

Add new content to old sections as secrets.

# Deprecated Notes

At a certain point the encounter "locks" and whatever FX the boss was threatening take hold. Reactions can respond to a scale of "intensity" levels (aggression, attack) as well as subcategorizations such as "fire" or "physical". Combat is a decoupled system that puts objects on the stack for other folks to ingest with their functions. hat is the wordle element contrasted with progression element? Some kind of linguistic system where you can click any word to "adopt" it into your Gambit and there are a ton of base calculations it can do.

Non-combat combat? "Narrative parsing" of prose to auto-generate Gambits?

- what if number of memorizable poems changes during session? will you be able to retreieve more with firebase/GetUserPoems?