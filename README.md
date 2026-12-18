# Meio Pets

Died and pulled the next pack without your pet? Meio Pets pulses the pet frame when it's
low, tells you when it dies and reminds you when it isn't back.

For WoW Forever. Does one job: watches your pet.

![A Voidwalker at 22% health in a fight, under the player frame: before, only the pet frame;
with Meio Pets, a red pulse around it](docs/before-after.png)

## What it does

For hunters and warlocks. When your pet's health runs low in a fight, its frame pulses red,
so you heal it or pull it back in time.

- Red pulse around the pet frame (Blizzard's or FlareUI's) under 35% health, or your own
  threshold
- A line with its name and a sound when your pet dies; a subjugated demon breaking free gets
  its own line, without the sound
- A few seconds after the fight, or after you are resurrected, a reminder when your pet
  isn't back: Call Pet, Revive Pet or summon your demon. Left to FlareUI wherever its own
  pet reminder would show
- A warning when your pet's mode is wrong for where you are: Aggressive in a dungeon,
  Passive while solo
- Hunters: a reminder to feed when your pet drops below happy, and a line when you level
  and your pet is 2 or more levels behind
- Warlocks: a line 15 seconds and a sound 3 seconds before a subjugated demon breaks free,
  unless MeioPlates gives its five-second warning instead. You also get a warning
  when your Succubus has Lesser Invisibility on autocast (on Forever a mob it
  hits first from invisibility evades)
- Off at first, in the settings: Growl, Torment or Suffering on autocast in a group with a
  tank; a feed button and key; a low food warning; warlocks pick a demon for solo play and
  one for groups, and get a line when another is out
- A sound with each warning, four to pick from; each warning can be turned off

In a fight the game hides pet health from addons, so low health then pulses without a
sound.

Settings: Esc > Options > AddOns > MeioPets, or `/meiopets`. New extras start off.

- `/meiopets test`: show the warnings now
- `/meiopets at <percent>`: warn under this much pet health, 10 to 80
- `/meiopets status`: what it could read in your last fight
- `/meiopets help`: every command

## Install

Use your addon manager (CurseForge, Wago), or unzip a GitHub release into
`World of Warcraft\_forever_\Interface\AddOns` and restart WoW fully.

## Feedback

Bugs, ideas or just a thumbs up: leave a comment on the CurseForge or Wago page you got it from. [GitHub issues](https://github.com/MeioNeiz/MeioPets/issues) are welcome too.

## More Meio addons

[Meio Trainer Compare](https://www.curseforge.com/wow/addons/trainercompare) | [Meio Next Stop](https://www.curseforge.com/wow/addons/leavebutton) | [Meio Auto Rank](https://www.curseforge.com/wow/addons/meio-autorank) | [Meio Meter Hover](https://www.curseforge.com/wow/addons/meterhover) | [Meio Map](https://addons.wago.io/addons/meiomap) | [Meio Alts](https://addons.wago.io/addons/meioalts) | [Meio DPS](https://addons.wago.io/addons/meiodps) | [Meio Nameplates](https://addons.wago.io/addons/meioplates) | [Meio Hub](https://addons.wago.io/addons/meiohub) | [Meio Stats](https://addons.wago.io/addons/meiostats) | [Meio Bags](https://addons.wago.io/addons/meiobags) | [Meio Fixes](https://addons.wago.io/addons/meiofixes) | [Meio Flight Times](https://addons.wago.io/addons/meioflighttimes) | [Meio Tooltips](https://addons.wago.io/addons/meiotooltipfold) | [Meio Autorun](https://addons.wago.io/addons/meioautorunturn) | [Meio Mail](https://addons.wago.io/addons/meiomail) | [Meio QoL](https://addons.wago.io/addons/meioqol) | [Meio TSM Browse](https://addons.wago.io/addons/tsmbrowse) | [Meio Shards](https://addons.wago.io/addons/meioshards) | [Meionomics](https://www.curseforge.com/wow/addons/meionomics) | [Meio Spike Check](https://addons.wago.io/addons/meiospikecheck) | [Meio BiS Extras](https://addons.wago.io/addons/meiobisextras) | [Meio Buff Thanks](https://addons.wago.io/addons/meiobuffthanks) | [Meio Flare Fixes](https://addons.wago.io/addons/meioflarefixes) | [Meio Flare Questie](https://addons.wago.io/addons/meioflarequestie) | [Meio Deaths](https://addons.wago.io/addons/meiodeaths) | [Meio Ding](https://addons.wago.io/addons/meioding) | [Meio Dungeons](https://addons.wago.io/addons/meiodungeons) | [Meio Errors](https://addons.wago.io/addons/meioerrors) | [Meio Escort](https://addons.wago.io/addons/meioescort) | [Meio Guild Race](https://addons.wago.io/addons/meioguildrace) | [Meio Notes](https://addons.wago.io/addons/meionotes) | [Meio Quests](https://addons.wago.io/addons/meioquests) | [Meio Rares](https://addons.wago.io/addons/meiorares) | [Meio Rolls](https://addons.wago.io/addons/meiorolls)

## Licence

[MIT](LICENSE)
