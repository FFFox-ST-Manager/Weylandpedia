# 20261231 Changelog

- Mien: everyone can browse every expression of the bonus outfits now. Wearing them still takes Paw Patrol Plus
- Alpha and Beta monthly keys now only have to be entered in one location each month. The home screen, Mien and the Character Downloader all unlock one another
- PromptOS: the Starting Scenario picker now works for Marnie, Chaska and Jade
- NaraNet: AnonRouter, NanoGPT, Z.ai and Google AI Studio now work through Custom URL (addresses are under the ? there), and unsupported providers tell you so
- NaraNet: Gemini 3.6 Flash and 3.8 Flash no longer count toward the daily Gemini limit ; feel free to use for LTMs or CopyCat or etc
- NaraNet: turning it off also turns off Model Mixing, and Core models shows the full list again
- NaraNet: fixed bugs around message failure detection. Model Mixing also now moves on to the next model if one is maxed out for the day
- security fix: the HelixMind message tracker was sending your Custom URL key to HelixMind even if it was for another provider. It only sends HelixMind keys now. No keys were logged, so you don't need to reset anything
- MuseBox: Ask Muse knows Weyland lore now, and personas can have heterochromia in the pixel creator 
- WeyPhone: new size slider on PC (Settings > Phone & Clock)
- phones: a lot more room to type in MuseBox and other WeyPhone apps
- Weyland Library: you can now hold the back button to return to the front page
- Foxfire Fortunes and Last Smoke can pause their music when you leave WeyTav (option in their settings)
- lorebook: species entries pick up everyday words like doggirl, catgirl and raccoon girl
- Chaska, Chloe, Marnie and Jade added to the character roster, Housing and Dorm Layouts
- created a restart button that will let you restart from within WeylandTavern without closing it (requires one last restart to get on the updated start bat/sh file)
- many bug fixes

**Characters Updates**

Chaska

- swapped two images in the greeting
- updated some expressions

Jade

- updated outfits to new versions

# 20261230 Changelog

- new WeyPhone app: NaraNet. See which models are healthy, switch by tapping one on the map, mix several models with your own percentages, and give PromptOS shifts like Hard Mode or Horror a chance to roll on each new reply. OpenRouter, the Claude API and custom endpoints can be mixed in with HelixMind. __Add it from the WeyStore.__
- NaraNet's Message Hacker runs texts, Copycat, PawXai, Foxfire and LTM memories on free OpenRouter models, so they don't use up your HelixMind messages (needs your own OpenRouter key)
- new WeyPhone app: MuseBox. Build a pixel sprite of your persona, save outfits and swap them mid-scene, ask Muse for help with a persona, and let Puppet draft your reply. __Add it from the WeyStore.__
- new WeyPhone app: Weyland Library. 84 illustrated books of Weyland lore, 4 of them locked away. You can also switch off a book's lore for your roleplays. It's free and uses no messages. __Add it from the WeyStore.__
- new WeyPhone app: Mika's Design Studio, by Mika (fdigl). A theme store for all of WeyTav, with an optional Discord layout and a button to share a message as a picture. __Add it from the WeyStore.__
- Foxfire Fortunes is now available for Paw Patrol Plus
- Foxfire Fortunes: new fortunes stay folded until you reveal them, chapters advance properly with Analysis on, and burning a fortune has actual fire now
- new Legacy Art Pack in the Character Downloader: 1,669 original expressions for 19 characters. Switch between current and legacy art in Mien
- lorebook: 33 new entries and over 75 updated ones. New lore includes Siberia, the Dushenki, Protogens, Avians, Ursamimi, Risumimi, Anthros, Aquans, Zhenlong, The Kiln and Keppler Cattle Farm
- 10 new subbots: Chaska, Marnie, Jade, Chloe, Kempa, Herman, Nicklas, Dottie, Josie and Kaylee
- new Smart Intimacy setting in PromptOS: a character's intimacy details are only sent once the roleplay gets there (on by default)
- new Prompt Order setting in PromptOS. Beta is the new default and lets Claude reuse more of your prompt on the Claude API and OpenRouter. Classic is the old order
- new "Third Party" narrative focus in PromptOS, for following side characters and NPCs
- characters talk more in ONYX and RUBY scenes (increased percentages by 15%)
- LTM memories can be twice as long
- fixed Vector Storage using the wrong embedding model (was set to small, now large). Your lorebook gets re-embedded once
- side apps now use GLM 5 Thinking by default, with DeepSeek V4.1 Flash as backup (the other way around for Copycat and Puppet) (we tested this, thinking does very well)
- NaraNet: HelixMind's Gemini models share a limit of 30 replies per 24 hours. Your own OpenRouter key isn't affected
- new Weyland Support window for exporting and importing lorebooks, personas, chats and WeyPhone data
- Chat History has a Backups button to view, restore or delete a chat's backups
- older chats pick up newly added outfits, and outfit codes work from the first reply
- fixed characters wearing the wrong outfit after reopening Mirror Weyland, Weybot or duo chats
- the Stop button now stops the whole reply when mixing models rather than being counted like an error
- failed messages that HelixMind refunds no longer count as used
- dorm rooms are no longer sent once the student living there is a junior
- phones: Back closes menus first and asks before leaving WeyTav, and side characters no longer get stuck on screen
- the WeyStore has new categories, and the home screen has a WeyPhone button
- many bug fixes

**Characters Updates**

Bianca

- fixed an expression typo

Briar

- underwear and naked new expression released

Chaska

- initial release to Beta

Hannah

- new expressions released

Jade

- initial release to Beta

Jenn

- new expressions released

Karmen

- new expressions released

Kiera

- main new expressions released

Lentyl

- full release

Loona

- fixed a few expressions

Marnie

- initial release to Beta

Nefara

- new expressions released

Nix

- new expressions released

Rivera

- new expressions released

# 20261120 Changelog

- New Beta prompt in PromptOS: **Beta Prompt 3**. Same as Current, but with a reworked scene sheet that reduces models from capitalizing ONE random word per SENTENCE
- The Character Thoughts switch is now on every character and intro that has thoughts, including Vera (all three intros) and Fawne
- Foxfire Fortunes: your mode (ONYX/RUBY/SAPH) shows in the header again during a story, and i've tweaked the prompt to improve the recognition of chapter changes
- Mien now credits the artist who drew each character's expressions
- Fixed "Couldn't find sprite file" in Mien on some characters
- Streamlined UI now shows "Auto-lock a chosen persona to the chat" in the persona menu (off by default)
- many bug fixes

**Characters Updates**

Bianca

- fixed an expression typo

# 20261119 Changelog

- Fixed bug preventing plus members from upgrading to platinum on the home screen
- WeyPhone apps and Foxfire Fortunes now use whatever API you have selected, the same as the chat (they were stuck on HelixMind)
- Foxfire Fortunes: your spread and an unsealed fortune survive a failed request or closing the phone, it has its own model picker with a backup, and you can edit the current chapter while it plays
- "Change Character's Costume" now opens Mien: **Wear, Keep on and Take off any outfit**, and browse each character's outfits on duo cards
- bonus outfits are now a Paw Patrol Plus perk (they were Platinum only)
- Mien hides Lingerie, Naked and Lounge while NSFW images are hidden. NSFW toggle is now on Mien
- many bug fixes


# 20261118 Changelog

- new WeyPhone app: Foxfire Fortunes (currently Paw Patrol Platinum exclusive, will become PP Plus after alpha testing). Ellie reads you a fortune, and your roleplay follows it like a loose script
- Foxfire Fortunes: pick what happens in each scene, set darkness, spice, pace and connection, give the story two endings, edit any line before sealing it in, and keep fortunes for later on the wishing branch
- Foxfire Fortunes is featured in the WeyStore, with screenshots on its store page
- new Starting Scenario picker in PromptOS: move a running chat forward to a later intro for Belle, Blake, Summer, Jenn, Serra, Lyris & Vesper, Nix, Willow, Hannah, Indigo, Ellie, Yue-Lin and Vera
- the "Move forward in the story?" warning now shows inside the phone
- Belle and Garrett now show up as textable when starting a group chat in WeyPhone
- Muse's story popup no longer opens on her custom start
- Bloom lore updated
- Sterling Hall: Eve and Rosa Faulkner's rooms corrected in Housing and Dorm Layouts, and Gaven and Roy no longer show on the 2nd floor
- many bug fixes

**Characters Updates**

Blake

- coding outfit updates

Ellie

- now secretly loves fortune telling and tarot culture (even if she doesnt believe in it)

Lyris & Vesper

- greeting image fixed

Summer

- greeting typo fix

# 20261115 Changelog

- fixed big menus freezing the page, most noticeable on phones (Change School Year or Scenario, starting a new Mirror Weyland chat, starting a new Kinsbane Manor chat)
- group texts can now observe your roleplay, same as one-on-one texts
- new PromptOS error help entry for "provider circuit breaker is open"
- Loona and Belle can now swap starting scenarios mid-chat from PromptOS (Roleplay Intro Context > Starting scenario)

# 20261113 Changelog

- scenario advancement for Lyris & Belle's new scenarios are setup
- expanded Last Smoke demo's dialogue, along with edits and fixes
- PawXai deafults to 4 prompts for new installs
- updated theme colors for Copycat 
- revised LTM prompt to push for explicit language when relevant

**Characters Updates**

Blake

- ear fixes

Summer

- greeting typo fix

# 20261110 Changelog

- new WeyPhone app: the WeyStore. Pick which apps are on your phone, drag them around to arrange your home screen, and sort them into folders. Removing an app only hides it, nothing you saved is deleted
- new: Last Smoke (demo), a noir card game with Belle, Eve and Astrid. __Add it from the WeyStore.__ It runs offline on your phone and costs no messages
- Mien can now lock an expression until you unlock it
- new experimental Character Thoughts switch in PromptOS for Summer, Belle and Loona (per chat)
- greeting pictures can show up larger on desktop (about 15% larger), tall ones especially
- new lore: demihuman heat cycles, Jericho's apartment, and an expanded Rustwood Cafe
- Vindica and Jericho subbots heavily upgraded (~5x their previous size)
- WeyPhone: only the thread you have open stays Linked, so two threads with the same person no longer both get read into the roleplay
- WeyPhone: Dash's portrait now shows up when the name "Dakota Ash" is used
- fixed Shani's blindfold color in the caravan lorebook (brown, not white)
- typo fixes across several characters

**Characters Updates**

Blake

- updated three outfits to new style
- added coding outfit

Bianca

- updated outfits to new style

Briar

- updated regular outfit to new style

Summer

- full overhaul and expansion: new personality, updated first greeting and updated first greeting art
- her parents, Vindica and Jericho, rewritten to match
- updated outfits to new model
- add harvest fairy outfit

Belle

- two new greetings with new art (same night)

REDACTED

- new art for both greetings
- small fixes to her personality, greetings and to Vortex
- updated outfits

Weybot

- updated Jade's outfits to new model

Karmen, Nefara, Professor Akiyama, Shani, Sofya, Tawny, Cerberus Sisters, Sunny, Briar, Muse

- typo fixes, restored age variables

# 20261105 Changelog

- big speed boost: no more ~3 second freeze before and after every message, and chats open about twice as fast
- automatic backgrounds rebuilt from scratch: way more backgrounds can show up now, picked by place, time of day, weather and holidays; also should now not affect locked backgrounds
- side character portraits now change with their own mood and keep it after a reload
- fixed portraits sometimes freezing on the old sprite after quick mood changes
- reply header fixes: Kinsbane and Muse headers display properly again, and "Ruby Hall" no longer turns into a mode badge
- HelixMind keys are now checked before saving, so a typo can't leave you without a key and fixed first-time setup sending every tier to the Beta channel link
- a verified Plus/Platinum password now also unlocks Alpha/Beta characters in the Downloader
- DeepSeek and MiniMax have been retired by HelixMind; anything set to them now uses Gemini 3.8 Flash
- WeyPhone: texting now works with characters that don't have personality data yet
- fixed several typos and bugs in the main lorebook

**Characters Updates**

Muse

- updated model recommendations
- example dialogue now uses your name

Rosa

- reworked the concert greeting's intro (punk show at the Kodo Bowl)
- fixed room number (#315)

Willow

- typo fix

# 20261101 Changelog

- added a year toggle to PromptOS to add the year to the header
- weyphone bug fixes

**Characters Updates**

Bastet

- fixed age variable

Lyris & Vesper

- added new greeter for Lyris

Yue-Lin

- updated naked outfit

Weybot

- updated Deredra's main outfit

# 20261014 Changelog

- new Error Message Information page in PromptOS to help troubleshoot common errors
- the Storytelling Settings button now opens PromptOS
- narrator choice no longer resets when using multiple tabs or devices
- scene sheets no longer show up in finished messages; a "Message Interrupted" notice now appears if a reply gets cut off
- one-click switch between Streamlined UI and Full UI
- Dorm Layouts is now a searchable Sterling Hall directory
- Character Downloader: downloads can now be queued and canceled, and characters can be removed
- WeyPhone: new Phone & Clock settings, Course Corrections can now apply to texting and Kressa, and tap-to-enlarge in Mien
- Long-Term Memory panel now works on phones
- side characters now appear when they're doing something in action text
- Baphomet Visibility added to PromptOS for Bap (replaces !Mute)
- Jenn, Summer, Ellie, Kris, and Blake subbots rewritten
- new lore, including Lohng Yahn and Bellucis, and Remy is now linked with the Cerberus Sisters
- many bug fixes

**Characters Updates**

Aiko

- updated lorebook commands

Kiera

- updated age

@Weytav Updates

# 20261010 Changelog

- bug fixes

**Characters Updates**

Tawny

- full release

# 20261005 Changelog

- four system prompts now selectable: Current, 2026, 2025, and Mini
- all prompts updated with new Sonnet 5.5 bypass and are now compatible with analysis toggle and Course Correction
- Course Correction modifiers added: new Hard Mode siblings targeting specific traits; custom Course Corrections also supported
- Narrators overhauled: unique per-narrator writing styles, secret lorebooks added, !Command roleplay entry (e.g. !Salem), OOC Mode access
- Copycat: Catnip stash added for storing and reusing prompts
- Gemini Filter Guide added
- Registrar Weyphone: timestamps and bot messages can now be edited
- Kinsbane Manor, Mirror World, Muse, & Weybot prompts reworked
- many bug fixes

# 20260928 Changelog

- expression bug fixes
- other bug fixes

**Characters Updates**

Rein

- fixed age variable

Weybot

- added a full Jericho main outfit
- added subbot images for all subbots

Yue-Lin

- removed background from main outfit

# 20260924 Changelog

- fukuroumimi lore added
- added the Sam subbot
- new subbots released for Tawny
- added the WU Library
- many updates to the WeyPhone
- added several backgrounds
- several bug fixes
- other special changes detailed in Lucky's announcement

**Characters Updates**

Cerberus Sisters

- Neshe's naked outfit has been added

Dash

- updated greeting

Kris

- full release
- updated greeting

Nefara

- removed bg from main outfit

Sofya

- edited lingerie outfit
- edited naked outfit
- full release

Sunny

- main outfit added

Tawny

- initial Alpha release

Yue-Lin

- new greeting released

# 20260828 Changelog

- moved the beta prompt to the main prompt and updated the beta prompt

**Characters Updates**

Rosa

- updated main outfit

Sofya

- added naked outfit

# 20260731 Changelog

- Added a Weybooru app to the WeyPhone
- WeyPhone bug fixes
- Weybot now leaves initial user message in chat for rerolls/edits
- api migration for the new backend for our provider has been introduced to reduce the need for manually handing out new keys

**Characters Updates**

Lurkle

- removed chat mode

Muse

- updated lorebook and prompts

# 20260725 Changelog

- fixed some bugs and added new wallpapers for the WeyPhone
- added the alarm app to the WeyPhone
- added a new subbot pertaining to Vera
- added more lore about the Oribasa Clan

# 20260719 Changelog

- new phone app inside WeylandTavern inspired by Aerosplat; see Lucky Log for details
- Bug fixes in a few spots, including side expressions, Kris' hard mode, etc

**Characters Updates**

Cerberus Sisters

- naked outfit added for Astrid

Rivet

- lingerie and naked outfits added

Sofya

- added lingerie outfit

# 20260709 Changelog

- new ltm creation system for parallel ltm creation while rp'ing
- new beta prompt prepared for better bypass with Sonnet 5.0
- several more speed optimizations completed by the awesome Shiru!
- new backgrounds, including Mama's Den and Karaveia

**Characters Updates**

Muse

- updated prompt to work with Sonnet 5.0

Rein

- removed backgrounds from outfits

Sofya

- released to Beta

Vera

- main greeting updated
- new greeting

Willow

- removed backgrounds from outfit

# 20260702 Changelog

- Shiru did a major overhaul of the coding backend, significantly reducing the lag when sending or receiving messages, as well as when changing chats!
- updated the main prompt to work with Sonnet 5.0
- added a Hard Mode option for the main prompt
- updated the Weyland Router extension
- updated Vera's lore

**Characters Updates**

Belle

- updated prompt

Sofya

- updated prompt
- removed background from main outfit

# 20260626 Changelog

- added the Weyland Router extension
﻿
**Characters Updates**

Seth

- removed backgrounds from outfits

Summer

- updated main greeting with the new phone formatting

Sofya

- added main outfit

Weybot

- added Nathan's main outfit

# 20260620 Changelog

- added the regenerate option back to the simplified ui
- several bugfixes from the last update
﻿
**Characters Updates**

Kressa

- finished her prompt

Sofya

- released to alpha

# 20260619 Changelog

- new system prompt
- lauren narrator overhauled
- overhauled ui for new users to simplify the WT experience
- added the city of Karaveia Dun and the Koumenese culture
- added some several new subbots
- added the option to make the RP POV settings per chat if desired
- added the old prompt as an option called Old Prompt 2026

**Characters Updates**

Briar

- added her last name, Adeyemi

Gemini

- updated base set of expressions

Khepri

- added his indoor outfit

Kressa

- rearranged original greeting
- added her second greeting

Nara

- finally released to ä̵̻́̈̑ḽ̴̏̆̀p̴̫͛̎̚h̸͍͛̽̐ȧ̵͍̲
- fully released
- outfits ḁ̷͗d̷͕͚͔͝ḍ̸͓́ë̶̯̘͠d̷̠̣̊̀
- community outfits added

Sunny

- updated greeting to correct Professor Akiyama's name

Yue-Lin

- updated thought instructions

# 20260522 Changelog

- added a 'None' option for Weybot silhouettes
- updated command list help button
- added some bug fixes for the Registrar Expressions
- added a home button to the buttons along the bottom to close out chats easier
- updated Muse's expression sets for the side character loader and Weybot to use the correct expression set based on nsfw settings

**Characters Updates**

All Characters

- updated splash text to match their blurbs from the cast page

Lucy

- removed backgrounds from their pajamas and naked set

# 20260509 Changelog

- made background less transparent for official theme
- Character Expressions has been added to the registrar; see [Discord]( https://discord.com/channels/1250835886216577034/1360763769063477380/1502026022693114008) for more details
- fresh installs will now use sonnet 4.6 rp for initial models

**Characters Updates**

Dash

- added her naked outfit

# 20260501 Changelog

- added a new one-time popup for new users that instructs them on how to open the Character Downloader
- fixed a typo in the Muse Turbo menu

# 20260427 Changelog

- adjusted the Weybooru extension based on user feedback

**Characters Updates**

Muse

- added a turbo mode toggle in the clothing button
- added a few extra sfw expressions for a bit of variety

# 20260426 Changelog

- added 30 new backgrounds surrounding travel and Ellie's home in Japan, courtesy of Senpai
- a new extension to let you see the Weybooru from inside Weyland Tavern courtesy of Josh
- a new extension to let you see the uptime of common providers from inside Weyland Tavern courtesy of Josh
- updated prompt and LTM prompt
- updated Muse, Thorne, and Lexa subbots
- add a new location and subbot for Mama's Den
- added a warning when turning the LTM prompt too low
- added pfps for characters in social media while html is enabled in settings

**Characters Updates**

Ellie

- fully released

Khepri

- added Kephri's outdoor outfit

Kris

- added Kris' regular outfit

Lucy

- removed background from her lingerie outfit

Muse

- prompt overhauled
- added main expression set, as well as a sfw expression

Yue-Lin

- fully released

# 20260413 Changelog

- added a clothing tracker to the footer
- adjusted the side character loader to adjust size based on available space, rather than matching the left expression's size

**Characters Updates**

Aiko

- nude and college outfits added

Ellie

- released to Beta

# 20260410 Changelog

- updated some of the keyword targets for Kinsbane backgrounds
- fix a bug where the side character loader would duplicate characters
- added a 'current setting' to the Focus and RP types setting menu

**Characters Updates**

Aiko

- underwear outfit added

Ava

- backgrounds removed

Bap

- backgrounds removed

Briar

- naked outfit added

Loona

- fixed Turbo drunk mode

Luna

- backgrounds removed

Lentyl

- backgrounds removed

# 20260406 Changelog

- character downloader setup updated by @Shiru and @fdigl, along with improvements to the download system to reduce update sizes
--- all already downloaded characters will be automatically tracked and updated with this system
--- characters are now downloaded inside WeylandTavern itself by clicking on the 'Open Weyland Roster' button
- over a hundred new backgrounds created by @Senpai
- Mirror Weyland's prompt has been updated to the new prompt system
- added a custom Helix Tracker for users who are not yet using the Helix Tracker
--- this lets users track their message counts without altering the Config file, simplifying the process
- added the subbot Kyana
- added several new subbots and locations exclusive to Ellie
- added a new location, Somnia
- the actual school years have been added to the prompting for new chats
--- Freshman year is 2020-2021, Sophomore year is 2021-2022, and so on
- an LTM snooze button has been added
- all underwear outfits are now behind the NSFW toggle

**Characters Updates (Inital Downloads Required for New Characters)**

Aiko

- base outfit added

Belle

- backgrounds removed from her Punk and Cozy sets

Dash

- underwear outfit added

Ellie

- initial release on Alpha

Gemini

- updated greeting
- base outfit added

Hannah

- updated naked outfit

Indigo

- new greeting

Kinsbane Manor

- updated prompt

Kris

- initial release on Alpha

[Redacted]

- new greeting added
- updated prompt

Summer

- updated greeting

Weybot

- updated starting questions

Yue-Lin

- updated greeting
- released on Beta

# 20260301 Changelog

- added Josh's amazing Cast Page to the character info, replacing the old list
- added full subbots for Lexa, Ben and Gaven, as well as reworked Leo and Nathan
- fixed a few bugs involving the different message modes
- added the option to re-add the old HTML custom prompting back into the prompt

**Characters Updates (Inital Downloads Required for New Characters)**

Belle

- backgrounds removed from Naked set

Gemini

- updated greeting to fix incorrect last name

# 20260226 Changelog

- fixed a few bugs involving the different message modes
- added the option to re-add the old HTML custom prompting back into the prompt

**Characters Updates (Inital Downloads Required for New Characters)**

Belle

- updated greetings to have the location point out it is Rivera's party
- made cocaine one of her 'never deals out' drugs

Rosa

- updated greetings to have the location point out it is Rivera's party

# 20260225 Changelog

- introduced a new system prompt
- added the ability to continue using the old prompt in the new menu
- introduced new intimacy modes, Ruby, Sapphire, Onyx, and Opal
- introduced a new thinking system
- completely restructured the settings menu button
- updated the typing indicator extension to the newer Typing Indicator Plus
- added two new themes by Mika for WT
- added twenty new backgrounds curtesy of Senpai
- added the Muse, Yue-Lin, and Tessa subbots
- revamped several subbots
- added an option to set the expression to only show one of the two sisters for Lyris & Vesper in the costume menu
- updated Kiera's last name of Bromwell, Shani's last name of Rashid, and Bianca's last name of Moore
- Belle and Dash are now roommates
- updated a few lore entries
- updated greetings to remove human ears from some of the greeting pics
- fixed a bug in Group Chat creations

**Characters Updates (Inital Downloads Required for New Characters)**

Belle

- removed background from her main and lingerie outfits
- updated character

Blake

- greetings rearranged to be in chronological order
- removed background from her expressions

Blake & Serra

- full duo expression sets made for the sisters

Dash

- added base outfit
- full release

Hannah

- removed background from her expressions

Indigo

- updated character

Karmen

- full release

Koshizu

- removed background from her expressions

Lentyl

- released to Beta

Lucy

- updated character

Lurkle

- updated main outfit

Muse

- added lorebook for new prompting

Nefara

- added base outfit

Professor Akiyama

- removed background from her expressions

Rein

- added naked outfit

Rosa

- added a new Jacket outfit

Vera

- removed background from her expressions

Vindica

- added main outfit to Weybot

Yue-Lin

- released to Alpha

Weybot

- revamped prompt

# 20260108 Changelog

- fixed a bug for the 'current LTM' count when changing the global amount
- fixed a bug with the LTM Reroll system
- updated Weybot's OC system to prevent possible name overlap with official characters in the future
- added a new Paw Patrol Plus feature to add a secondary character to chats
--- randomly pulls a secondary character when their names appears in rp like so: `__Name:__`
--- set to not activate on mobile devices because of lack of screen space
--- set to only use official characters
--- can be turned off and on in the settings
--- extra costumes not available for side characters
--- expression is tied to main character's expression

**Characters Updates (Inital Downloads Required for New Characters)**

Lentyl

- main outfit added

Lyris & Vesper

- main outfits and casual outfit released
- 'dual' expressions now fully setup

Warren

- removed background from her expressions

# 20251230 Changelog

- fixed a bug for the local narrator system
- restructured the LTM system to no lose track when users delete messages

**Characters Updates (Inital Downloads Required for New Characters)**

Bastet

- full release

Dash

- initial release on Beta

Khepri

- full release

Nefara

- full release

Shani

- full release

# 20251223 Changelog

- updated Rosa's greeting images
- Weybot's OC pathing has changed from `Weybot/OC's Name/Regular Outfit` to `OC's Name/Regular Outfit`
- updated okamimimi, makohire, and nekomimi lore
- the Sunrise festival and the Caravan have been added during the month of May, including backgrounds for the new locations
- updated main prompt
- several new subbots added, including Bastet, Miu, Nefara, Khepri, Sobek, and Shani

**Characters Updates (Inital Downloads Required for New Characters)**

Bastet

- initial release on Beta

Bianca

- removed backgrounds from expressions

Briar

- added her naked outfit

Cerberus Sisters

- full release
- Astrid character and greeted updated
- Astrid and Neshe's lingerie outfits added

Eve

- removed background from her expressions

Karmen

- released to Beta
- removed background from her expressions

Khepri

- initial release on Beta

Kiera

- removed background from her expressions

Mika

- added her ribbon and Santa outfits

Nefara

- initial release on Beta

Professor Akiyama

- full release
- main three outfits added

Rivera

- added her cheerleader and Santa outfits
- removed background from her other expressions

Shani

- initial release on Beta

# 20251214 Changelog

- the downloader issue has been solved thanks to Shiru!
- added an option to change the current LTM Counter to adjust for deletings messages, etc
- four new subbots, including Lentyl's best friend Remy and his family

**Characters Updates (Inital Downloads Required for New Characters)**

Lentyl

- initial release on Alpha

# 20251211 Changelog

- added a fix to some of the downloader issues, thanks to Shiru
- updated LTM creation
- updated texting ui
- updated Beta prompt

**Characters Updates (Inital Downloads Required for New Characters)**

Karmen

- added her hoodie and naked expression sets

Lurkle

- added her underwear expression set

# 20251208 Changelog

- added a 'current chat' option to changing narrators for one-offs

**Characters Updates (Inital Downloads Required for New Characters)**

Karmen

- initial release on Alpha

# 20251203 Changelog

- updated Exchange entry

**Characters Updates (Inital Downloads Required for New Characters)**

Mika

- updates to character prompt

Vera

- complete overhaul of character prompt
- added lingerie expressions

# 20251202 Changelog

- fixed thoughts for Drunk Jenn and Fawne from being removed

**Characters Updates (Inital Downloads Required for New Characters)**

Lurkle

- overhaul of character prompt and greetings

Sunny

- full release

# 20251130 Changelog

- updated Nix and Sunny's info to include roommate
- fixed the texting html to be client side only and reduce token count, curtesy of Shiru

**Characters Updates (Inital Downloads Required for New Characters)**

Sunny

- updated greeting with images
- Beta release

# 20251127 Changelog

- updated temperature for HM models

**Characters Updates (Inital Downloads Required for New Characters)**

Indigo

- removed the doomsday counter from Indigo's whiteboard

Sunny

- updated greeting with the Professor's new name

Professor Akiyama

- initial release on Alpha

# 20251126 Changelog

- added Beta Prompt testing for Beta and Alpha users

**Characters Updates (Inital Downloads Required for New Characters)**

Indigo

- tuned her whiteboard to keep it from leaking into the world

# 20251124 Changelog

- reworked the entire background selector process to speed up processing while increasing accuracy
- added a visual warning popup when too much world info gets pulled
- set the new default for how many messages are loaded at once on the webpage to 75 (does not effect how much goes to the AI)
- turned text shadow off by default for new installs
- newly reworked prompt
- introduced the narrator system and added four new narrators
--- Default: no narrator flair
--- Lucky: Grounded, balanced
--- Salem: Dark, emotional
--- Lauren: Romantic
- two new dining halls added
- Senaka Boulevard reworked
- added three new subbots, including Professor Yamada

**Characters Updates (Inital Downloads Required for New Characters)**

Aiko

- corrected folder structure for zip file

Indigo

- taught Indigo how to underline and bold her words

Sunny

- initial release on Alpha

# 20251104 Changelog

- characters updated going forward should now open to the most recent chat, rather than defaulting to a new chat
- thanks to Shiru, the character downloader now includes an optional 'password entry' option to auto-download this month's alpha and beta files without manually doing so
- phone command fixed for Mirror Weyland

**Characters Updates (Inital Downloads Required for New Characters)**

Indigo

- gave Indigo her whiteboard

Serra

- updated Freshman greeting

# 20251101 Changelog

- updated LTM prompt

**Characters Updates (Inital Downloads Required for New Characters)**

Lyris & Vesper

- full release

Rosa

- full release

# 20251031 Changelog

- fixed LTM and lag issues with Mirror Weyland

**Characters Updates (Inital Downloads Required for New Characters)**

Mirror Weyland

- Beta release
- added Mirror Aiko, Kinsbane Manor, and Mirror Muse to the roster

# 20251030 Changelog

- improved phone command
- finally found background bug
- added extra guardrail for auto LTMs

**Characters Updates (Inital Downloads Required for New Characters)**

Blake

- Blake's secret has been added in

Mirror Weyland

- initial release on Alpha

# 20251027 Changelog

- added a new 'scenario switch' option to the school year button
--- if a character has an alternate scenario that happens in the future, you can now use the school year button to begin that roleplay scenario in your current roleplay without having to switch chats or move LTMs

**Characters Updates (Inital Downloads Required for New Characters)**

Blake

- updated Moonlight Festival scenarios

Koshizu

- removed backgrounds from her lazy day outfit

Kressa

- removed backgrounds from her outfits

# 20251024 Changelog

- did a major update to the character downloader
--- alpha and beta characters are now included in the main downloader
--- alpha and beta characters will now support auto-updates after being downloaded once in the new downloader, so long as you still have alpha and beta access
--- files are now hosted on a new site that supports better stability for downloading and download speed
- added a language option to the menu to change the base language of chats

**Characters Updates (Inital Downloads Required for New Characters)**

Cairo

- removed backgrounds from all outfits

Serra

- revamped character and history

# 20251023 Changelog

- revised main prompt
- changed back to script only character selecting for Weybot and Kinsbane, as the extension is still too buggy
- put in extra guardrails to get Weybot's expression chooser better in line

**Characters Updates (Inital Downloads Required for New Characters)**

Blake

- updated greeting scenario context for main greeting

[Redacted]

- removed backgrounds from all her outfits

# 20251022 Changelog

- updated regex to better work with the new footer
- added a background for construction sites
- fixed a bug where the custom start instructions would show instead of a clothing code
- added the !Drama command as a full command and not just a button
- finished updating all character image files to the smaller size, reducing total file size by 60%

**Characters Updates (Inital Downloads Required for New Characters)**

Blake

- major overhaul of character and history

Briar

- background removed from regular and lingerie outfits

Koshizu

- background removed from regular outfit

Lyris & Vesper

- updated greeting context

Rosa

- background removed from naked outfit

Vera

- updated speech and thought prompts

# 20251019 Changelog

- fixed bug prompting for ' instead of " for speech

**Characters Updates (Inital Downloads Required for New Characters)**

Lyris & Vesper

- updated greeting
- released to Beta

# 20251018 Changelog

- created a new expression system to choose both outfits and expressions better, setup as a new footer at the bottom of responses
- greetings are now going to be updated with a calendar date; this will be updated in piecemeal along with smaller file sizes to not overload downloads all at once
- character with enabled thoughts setup now have a random number of thoughts to insert per response to vary it up
- basic drunk behavior has been enhanced in the prompt
- melodramatic and overly exaggerated narration has been curbed in the new prompt to use more grounded, realistic language

# 20251015 Changelog

- updated prompt to improve character progression
- updated Hellhound lore info

**Characters Updates (Inital Downloads Required for New Characters)**

Belle

- updated main and punk outfits
- added a new cozy outfit

Eve

- updated internal description

# 20251014 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Cerberus Sisters

- background removed from Neshe's main outfit

Rosa

- changed her dorm room to 315 to be adjacent to 317 and bathroom suite mates with Eve

Eve

- added a new alternate greeting

# 20251013 Changelog

- updated LTM prompt to try and avoid robotic type memories
- updated vector settings to greatly improve vector pulling, as well as improve response times on slowly devices that still used local vectoring (see Lucky's announcement for details)

**Characters Updates (Inital Downloads Required for New Characters)**

Blake

- updated greeting to match change in timeline for drunk greeting

Rosa

- removed backgrounds from her main outfit

Summer

- added major to bot's main info

Vera

- removed backgrounds from her images

# 20251008 Changelog

- fixed a bug with visual novel mode

**Characters Updates (Inital Downloads Required for New Characters)**

Cerberus Sisters

- updated Fawne's greeting and scenario

# 20251005 Changelog

- added new lore about the founding of Weyland University

**Characters Updates (Inital Downloads Required for New Characters)**

Briar

- added her pet rock

# 20251004 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Cerberus Sisters

- updated age order (no redownload required, but send a !Refresh)

Weybot

- updated Weybot to support underwear and naked costumes (no redownload required)
---OC sets now support underwear and naked sets, and has been expanded to support 3 OC sets at once (images need restructured to support new folder structure that can be found in the costume guide in the costume button)

# 20251003 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Kai

- updated scenario context

# 20251002 Changelog

- added a 'Reroll Last Created LTM', which auto-deletes the last LTM and retriggers sleep for you
- added the option to set any model on the HelixMind api as your default 'LTM Model', for if you prefer a certain model's way of making LTMs

# 20250930 Changelog

- added the ability to just send 'two names' with the !Conscience command, so that the numbers don't have to be memorized
--- example: !Conscience - Kai and Kiera
- added new backgrounds, including Sterling Dormitory, car interior, lecture halls, and the dormitory hallway
- updated lore entries for incubus, succubus, and demonids

**Characters Updates (Inital Downloads Required for New Characters)**

Cerberus Sisters

- updated Neshe's greeting, scenario, and personality (use !Refresh on existing runs for personality update)

Kressa

- updated prompt, personality, knowledge, and greeting

# 20250922 Changelog

- made the arrow button for rerolls and alternate greetings more obvious
- reinforced the guardrail to prevent ghost lorebooks in new chats
- added seven new backgrounds, including Soft Pike, Red Lantern, and Tetsuya
- updated LTM creation to hopefully not skip entries anymore
- updated system prompt and LTM prompt
- added the !Conscience Commands with 7 starting duos:
--- If no number is given, the summoned duo will be random
--- !Conscience1 - Blake & Mika
--- !Conscience2 - Lucy & Jenn
--- !Conscience3 - Blake & Serra
--- !Conscience4 - Kai & Kiera
--- !Conscience5 - Summer & Rivera
--- !Conscience6 - Lyris & Vesper
--- !Conscience7 - Rosa & Eve

**Characters Updates (Inital Downloads Required for New Characters)**

Briar

- lingerie outfit added

Cerberus Sisters

- Astrid's main outfit's background has been removed
- Neshe's main outfit added

Rein

- lingerie outfit added

Vera

- nude outfit added

# 20250916 Changelog

- fixed a line in the script that could mess up non-English LTMs

**Characters Updates (Inital Downloads Required for New Characters)**

Rosa

- updates to personality and greeting
- released on Beta

Warren

- updated greeting to match shift times

# 20250914 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Cerberus Sisters

- Neshe's internal appearance updated (requires a !Refresh on existing runs)

Eve

- full release
- third pic regex reinforced to make sure it triggers

Kai

- transparency added to main outfit

Muse

- full release

Rein

- full release

# 20250911 Changelog

- updated LTM creation for Cerberus Sisters to be pov of individual sisters
- changed how expressions work for dual/triple character cards

**Characters Updates (Inital Downloads Required for New Characters)**

Cerberus Sisters

- appearance updated

Eve

- release on Beta

Lyris & Vesper

- main outfit added

# 20250910 Changelog

- added subbots for Adrian, Mason, Travis, Garrett, Richard, and Margaret
- updated LTM creation for Cerberus Sisters, Blake & Serra, and Lyris & Vesper

**Characters Updates (Inital Downloads Required for New Characters)**

Belle

- new greeting released

Lyris & Vesper

- initial release on Alpha

# 20250909 Changelog

- updated !Refresh to now have the command also update a character's personality to their latest version in existing runs
- modified the LTM for new chats so that the harmless error warnings about missing LTMs will only appear if deleted, not if an error happens during creation

**Characters Updates (Inital Downloads Required for New Characters)**

Belle

- new greeting released

Rein

- initial release on Beta

# 20250906 Changelog

- added a new location: Kodo Bowl Amphitheater
- added subbots for Eve, Briar, Rosa, Neshe, Astrid, and Fawne
- updated Belle's subbot and added the Never Ender

**Characters Updates (Inital Downloads Required for New Characters)**

Belle

- new greeting released

Cerberus Sisters

- released on Beta

Rosa

- initial release on Alpha

# 20250903 Changelog

- fixed a bug for the Weylandpedia for mobile users
- improved the ui buttons for the Weylandpedia for mobile users
- adding scaling to the character id cards in the Weylandpedia for mobile users

**Characters Updates (Inital Downloads Required for New Characters)**

Briar

- updated main outfit

Kiera

- updated greeting and profile pic

Luna

- added naked outfit

Lurkle

- added base outfit

# 20250831 Changelog

- fixed a bug for the Weylandpedia for mobile users
- improved the ui buttons for the Weylandpedia for mobile users
- fixed a bug when making LTMs

**Characters Updates (Inital Downloads Required for New Characters)**

Mika

- added three new outfits

# 20250830 Changelog

- added background for the 7-eleven
- added a lorepedia for WeylandTavern from the home screen
- Lurkle room changed to 171
- Willow room changed to 383
- attempted a fix for deleted messages and added an internal bug-log to chat files for checking

**Characters Updates (Inital Downloads Required for New Characters)**

Briar

- updated Briar's thoughts

# 20250822 Changelog

- clarified Muse's instructions for first time users
- tweaked Bap, Warren, and Belle's personalities

**Characters Updates (Inital Downloads Required for New Characters)**

Aiko

- full release

Kinsbane Manor

- full release

Lurkle

- full release

Muse

- tweaked lorebook entries
- released officially on Beta

Seth

- full release

Willow

- new alternate greeting

# 20250821 Changelog

- added Briar's and Eve's dorm room infos
- added Willow's dorm room, Briar's dorm room and the observation room backgrounds
- updated scenario context for Jenn's initial start and Kai's initial start
- added an extension to improve character image switching in Weybot and now in Kinsbane Manor
- added new locations at the end of the Boulevard: 7-Eleven and Soft Pike Trailer Park

**Characters Updates (Inital Downloads Required for New Characters)**

Cerberus Sisters

- initial release on Alpha

Eve

- initial release on Alpha

# 20250815 Changelog

- fixed blank options on the costume button

**Characters Updates (Inital Downloads Required for New Characters)**

Muse

- initial Alpha release

# 20250814 Changelog

- added a better guardrail to prevent 'fake' new starts

**Characters Updates (Inital Downloads Required for New Characters)**

Briar

- initial full release

# 20250812 Changelog

**Characters Updates (Initial Downloads Required for New Characters)**

Bianca

- naked outfit added

Luna

- underwear outfit added

Mika

- fixed some scenario context info

# 20250807 Changelog

- updated context window settings for better stability

# 20250805 Changelog

**Characters Updates (Initial Downloads Required for New Characters)**

Rivera

- adjusted greeting

Summer

- adjusted cheer greeting
- Summer's main greeting and cheer greeting have been moved to freshman year
- Summer's festival greeting has been moved to Sophomore year

# 20250804 Changelog

- added an auto 'new chat' reload if a new chat is detected to be a 'fake' new chat

**Characters Updates (Inital Downloads Required for New Characters)**

Nix

- removed bg of date outfit

Willow

- updated main outfit

# 20250803 Changelog

- added guardrails to the character viewer
- added an auto-delete for blank messages and a toast message informing the user of it

**Characters Updates (Inital Downloads Required for New Characters)**

Jenn

- enhanced drunk start

Willow

- added main outfit

# 20250727 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Aiko

- initial release on Alpha

Bap

- full release

Kiera

- full release

Luna

- full release

Lurkle

- released to Beta

Mika

- full release

Seth

- released to Beta

Kinsbane Manor

- revamped the lorebook to work better on runs

# 20250726 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Kinsbane Manor

- initial release on Alpha

# 20250725 Changelog

- updated LTM creation processes to try to prevent accidentally deletions caused by stopping creation mid-progress or receiving an invalid response from the provider
- put in a guardrail to try and prevent any random message deletions caused by invalid responses by providers

**Characters Updates (Inital Downloads Required for New Characters)**

Bap

- Bap's hair length has been fixed for new runs

# 20250721 Changelog

- updated prompting and ltm settings to combat model forgetfulness

**Characters Updates (Inital Downloads Required for New Characters)**

Bap

- small change to prompt for new runs

# 20250718 Changelog

- updated to newest version of SillyTavern
- made the current theme save before using the character viewer

**Characters Updates (Inital Downloads Required for New Characters)**

Bap

- initial release on Beta

# 20250716 Changelog

- fixed an issue with the manual and automatic LTM converging
- Luna, Gem, & Rivera's rooms have been updated
- new location and updates:
--- Senaka Boulevard
--- Black Barrel Bar
--- Tetsuya Market
--- Red Lantern Ramen
- new subbot Dimitri Volkov at Black Barrel Bar
- updated the City, Okamimimi, and Kitsune trait info
- added instructions to prompt to enhance dynamic npcs
- adjusted sensory details in prompt
- fixed duplicate tail/ear prompt reminder from repeating

# 20250714 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Luna

- initial release on Beta

Mika

- initial release on Beta

Rivera

- new outfit added

# 20250713 Changelog

- more regex extension work by Shiru

**Characters Updates (Inital Downloads Required for New Characters)**

Rivera

- main outfit added
- full release

# 20250711 Changelog

- more regex extension work

**Characters Updates (Inital Downloads Required for New Characters)**

Rivera

- initial release on Beta

Seth

- four outfits added and main outfit updated

# 20250708 Changelog

- fixed an error causing empty prompts
- tuned down the prompts and 3rd person pov injector
- added Koshizu and W̷̆̾i̷͛̒l̷̿̚l̴͋̈o̴̕̚w̵̮̿  as subbots
- the trees stir with the wind

**Characters Updates (Inital Downloads Required for New Characters)**

Lurkle

- updated prompting

# 20250707 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Seth

- initial release on Alpha

# 20250706 Changelog

- tuned down the prompts and 3rd person pov injector
- the trees stir with the wind

**Characters Updates (Inital Downloads Required for New Characters)**

Ava

- main greeting now happens during Sophomore year
- nude outfit added

Blake & Serra

- full release

Gemini

- full release

Kiera

- initial release on Beta

Lurkle

- initial release on Alpha
- new chat toggle button added for Lurkle

Summer

- popular girl clique formed

W̷̆̾i̷͛̒l̷̿̚l̴͋̈o̴̕̚w̵̮̿ 

- The Trees have shifted to the main campus
- The Weeping Willow has appeared

# 20250704 Changelog

- removed duplicate character viewer buttons
- added an occasional reminder to Sonnet for tails and ears but lost track of the trees
- integrated a new toggleable SM/EM mode system, which can be toggled in the settings

**Characters Updates (Inital Downloads Required for New Characters)**

Ava

- underwear outfit added

# 20250630 Changelog

**Characters Updates (Inital Downloads Required for New Characters)**

Cairo

- updated character prompt
- full release

Koshizu

- full release

# 20250629 Changelog

- put backup guardrails in the case of any errors while using the character viewer by refreshing the webpage
- adjusted Ava's cheek rubs to work on old runs

**Characters Updates (Inital Downloads Required for New Characters)**

Warren

- added new outfit

# 20250626 Changelog

- added a mobile exclusive 'Character Viewer' button to get a full shot of the character's image during chat
- reinforced Nibble's existence as a goldfish
- adjusted dorm layout

**Characters Updates (Inital Downloads Required for New Characters)**

Ava

- added cheek rubs

# 20250625 Changelog

- updated token limits to avoid some cases of blank messages
- new house party backgrounds
- removed POV settings from Kressa

**Characters Updates (Inital Downloads Required for New Characters)**

Belle

- added full home layout to Rivera's house party. Go explore!

Kai

- Nibbles has returned

# 20250622 Changelog

- Remove shadowban bypass. Haven't had evidence of shadowban in a while and will free up 250 tokens
- Tuned character agency instructions to be less combative sounding, should make some characters less cyclical with getting upset
- Decreased emphasis on characters being able to refuse user. I think previous reading suggested they should disagree just to disagree
- Instructed the bot that if the char and user separate, it should use that as an opportunity to depict the char in a slice-of-life manner
- Made changes to make dialogue more human-like with realistic pauses and etc being heavy weighted
- Revised capitalized words - can now be when a character is being "loud", even if not yelling
- Reworked asterisks, explicitly gave permission to 

**emphasize** and ******bold****** words and add tildes for flirtatious remarks~

- Reordered sensory info; less smells?
- Stressed for bot to remember clothing and environmental damage and to address it if appropriate
- Stressed natural dialogue again. Gave permission to add extra letters to ahhhs and mmms and uhhs and etc
- reworked EM with emphasis on character authenticity being prioritized
- Small guardrail to encourage more realistic time shifts per message. aiming for 2-5 mins per message, not trying to be "realistic", but "game-like"
- Reinforced Blake/Serra sisterhood, Lucy/Jenn roommates, Blake/user roommates
- Made some tweaks to Blake, will have to see thoughts from blakeheads. Basically gave her permission to warm up and be affectionate, especially when remorseful
- Condensed section of Gemini for token efficiency
- Created a 3rd/1st person option in the settings to switch bot from first to third person during roleplay. Will affect the run you activate it on, as well as any new runs, but not old runs.
- Adjustments to make writing style more unique
- Attempted a fix for first message errors
- added 15 new backgrounds centered around Kinsbane

**Characters Updates (Inital Downloads Required for New Characters)**

All Characters

- updated regex to work with Shiru's extension

Ava

- main outfit updated

Gemini

- moved to Beta

# 20250616 Changelog

- restored the api key limit error messages
- added Shiru's auto-formatting extension to reduce regex bloat
- worked on the welcome screen for WeylandTavern a little
- improved LTM generation on recency and repetition

**Characters Updates (Inital Downloads Required for New Characters)**

Blake & Serra

- updated greeting

Blake

- updated main outfit

Jenn

- updated main outfit

Lucy

- updated main outfit

Nix

- updated main outfit

Warren

- added main, lingerie, and naked outfits

# 20250613 Changelog

- adjusted LTM generation for more consistency

**Characters Updates (Inital Downloads Required for New Characters)**

All Characters

dded blurbs to their descriptions to give a short handle in the character selector

- added some regex entries to fix new formatting issues

Ava

- initial release

Blake & Serra

- initial release on Beta

Gemini

- initial release on Alpha

Hannah

- initial release

Warren

- initial release

# 20250606 Changelog

- updated the main prompt
- added a persona choice to Weybot
- added the ability to cancel the new run questions on Weybot

**Characters Updates (Inital Downloads Required for New Characters)**

All Characters

- added some regex entries to fix new formatting issues

# 20250531 Changelog

- added in SillyTavern's newest updates
- more prompt updates
- major LTM prompt method overhaul
- Karmen's subbot was fixed
- added a hospital background

**Characters Updates (Inital Downloads Required for New Characters)**

Cairo

- Alpha release

Koshizu

- Beta release

Kressa

- Updated personal prompt

Jenn

- full release

Lucy

- full release

[Redacted]

- full release

Summer

- New costume released

Weybot

- Beta release

# 20250519 Changelog

- greatly updated main prompt
- removed message mode button and commands (!LM and the like will no longer work)
- LTM prompt worked on
- LTM warning one message before it creates
- added Koshizu to the roster list entry and roommate distribution list entry
- you can now start any non-Blake scenario as someone else's roommate by adding [New Roommate] to your first initial message

**Characters Updates (Inital Downloads Required for New Characters)**

All Characters

- updated for new prompt

Bianca

- full release

Koshizu

- Lingerie, Naked, and Lazy Day outfits added

Kressa

- beta release

[Redacted]

- drunk costume updated

Summer

- new costume released
- three costumes reworked to fit Summer better (lingerie, naked, and cheerleader)

Weybot

- added the option to start a Weybot run without being Blake's roommate
- more regex work to keep things in line

# 20250512 Changelog

- added an [Early Start] tag for initial messages that will set your rp in the early days of Weyland before certain events
- added Koshizu's room and background
- fixed some issues with the Message Mode buttons
- removed the old legacy Message Mode entries to prevent Message Mode messups

# 20250509 Changelog

- temperature fix for HelixMind added
- images should now properly scale on mobile devices and not stretch
- added formatting reinforcement for OOC starts and Weybot

**Characters Updates (Inital Downloads Required for New Characters)**

Bianca

- initial release on beta

Lucy

- fixed formatting on texting

Koshizu

- initial release on alpha

Kressa

- fixed formatting on final sentences

Weybot

- fixed a regex entry

# 20250508 Changelog

- 'Roommate Assignments' should now no longer be empty
- new subbot: Kellen
- ST default backgrounds are no longer tracked and can be removed

**Characters Updates (Inital Downloads Required for New Characters)**

Jenn

- initial release on beta

Kai

- description reinforced

Kressa

- initial release on alpha

[Redacted]

- initial release on beta

Lucy

- initial release on beta

Summer

- costume updates

Weybot

- initial release on alpha
- now allows personal expression sets for chosen OC

# 20250505 Changelog

- added a correct error message to api keys when running out
--- also reduced the 'out of messages' response time from 2 and half minutes to 5 seconds
- fixed a bug in the character auto-updater
- startup files now prompt user if an update failed to install to make the error more apparent to the user

**Characters Updates (Inital Downloads Required for New Characters)**

Kai

- fixed lorebook not being connected
- updated some parts of her character

Summer

- costume updates

# 20250504 Changelog

- updated some of the subbots to match the timing of your scenario now
--- In the earliest starts, Blake will not have dated Nathan, Lucy will still be rooming solo, Jenn will still be looking for a room, etc
- added a few new backgrounds
- shifted message modes back to all open to the AI, with the button now instructing the AI to shift between them
- added a confirmation message for passwords and an option in the settings menu to verify it as well
- adjusted the prompt to try to work with the recent Sonnet changes
- fixed a few of the scenarios acting up

**Characters Updates (Inital Downloads Required for New Characters)**

Kai

- initial release

Summer

- some edits to the Festival outfit

**20250429.5 Changelog**

- did some fixing on the Typing Indicator Extention
- removed canonical crushes from all but one subbot (main bots will still have them)
- fixed a tag bug for the costume menu

# 20250429 Changelog

- did some background work to help make things more stable
- added new backgrounds for Bianca and Cairo's rooms, as well as the library and library nook
- added new lore for heat cycles and altered the !Heat to work appropriately (part of the Paw Patrol Plus Tier)
- added the 'typing indicator' extension, which will show when the AI is typing while you wait

**Characters Updates (Inital Downloads Required for New Characters)**

Blake

- initial release

Summer

- new hoodie outfit

**20250426 Update**

- New character installer update: the next time you download a character, it will then auto-update the character whenever the character has a new version without you needing to redownload manually! Go Shiru!
- revamped password systems; currently looking into auto-passwords to help streamline everything.
--- There are now three tiers depending on subscription:
----- First Tier = No Password (Paw Patrol Basic + No Longer Subscribed)
------- Includes almost all base cast members and all alternate starts that exist within the Weyland Universe
----- Second Tier = Password for Paw Patrol Plus Tier
------- Unlocks special mechanic characters such as Aethal, as well as !Heat and auto-costume changing
----- Third Tier = Password for Paw Patrol Platinum Tier and above
------- Unlocks extra costumes for characters
--- Indigo is now free tier.
--- The QoL clothing button is now free tier.
--- All alt starts, including Tavern Tails, are now free tier.
--- Auto-BG mode is now free tier.
--- !Heat is now a second tier feature.
--- Auto-Costume changing is now a second tier feature.
--- Expanded Costumes past the base three are now a third tier feature.
- added Lucky's awesome mall background as well as festival backgrounds
- added a 'LTM Progress' note within the settings menu to let you see how close/far you are from the next LTM
- changed the LTM prompt up to help improve stability in LTM creation
- adding a trimmer to remove pre-message notes that Sonnet has been throwing out
- a professor has been put on probation after accusations of stealing the moon for Belle; legislation to follow

**Characters Updates (Seperate Download Required)**

All Characters

- version tracking
- Sonnet pre-message note trimming

Nix

- reverted more changes to bring her closer to the shapes experience

Vera

- initial release

# 20250418 Changelog

- repositioned costume codes to improve consistency.
- changed images to avif format, greatly reducing size.
- long-term memory prompt enhanced by Lucky.
- Indigo's subbot updated for Freshman runs.
- updated prompt settings to prevent overflow.

**Characters Updates (Seperate Download Required)**

All Characters

- costume code updates

Belle

- new name lore added

Serra & Summer

- costumes updated to avif format, greatly reducing size

# 20250413 Changelog

- put a safeguard in case people still had the old Nix.
- improved command consistency.
- 5 new backgrounds added, including the mall, movies, and Exchange
- professor enrollment papers processed and re-enrolled

**Characters Updates (Seperate Download Required)**

Summer

- outfit transparency improved

# 20250411 Changelog

- Updated Sonnet settings.
- A new professor has enrolled with Weyland University.
- Corrected Gemini's info from duplicating Tom's.
- Ava's online handle changed.

**Characters Updates (Seperate Download Required)**

Nix

- greeting updated

Belle

- punk outfit added

# 20250410 Changelog

- Shiru released an awesome character auto-downloader. Try it out! 
- all greeting images are now part of base WT, rather than individual characters to improve mobile support. 
- Weyland Tavern introduced in-world. Go visit. 

**Characters Updates (Seperate Download Required)**

All

- All characters are now 1st person for Greetings like Lucky originally had them. This should help keep the AI for acting for you.

Nix

- personality changes
- removed klepto tendencies

# 20250409 Changelog

- Added a version to the browser's title bar and a changelog
- !Phone changes: !Phone has been largely revamped. 

Changes:

The bot now has easy access to basic info on all characters, allowing them to post and interact seamlessly.

Lucky is more self aware.

Phone UI has been updated.

!Phone responses in general should feel more dynamic.

- !Camera: Has been adjusted to work more appropriately both in and out of NSFW context.
- Fixed the NSFW toggle not lining up properly between images and costumes.

**Characters Updates (Seperate Download Required)**

Nix

- Weyland Tavern Debut
- New Alt Greeting
- Five Outfits
