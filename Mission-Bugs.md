# Challenge Mode+ Bugs
Apologies in advance, for any issues experienced in playing Challenge Mode+ 😅 

## Shared Trial Action Input Commands
Certain moves share the same internal data used to clear their respective trial action & as a result, this can lead to a trial action being cleared with the incorrect version of the move. In example, this can be easily seen with Akihiko's Maziodyne (C) or (D) SP move. Both versions of the move will clear a trial action dedicated to a specific version , such as "Maziodyne (C) - 214214 + C". As for fixing this, there's not really anything that can be done besides using the game's hit count or damage checks to clear the trial, but this is a messy solution that allows for other moves to clear the trial if the condition of hit count or damage dealt is met.

## Sukakaja Normal Attacks
When Yosuke uses Sukukaja, there isn't any way to clear moves that are normal attacks until a special move is cleared first. I'm not sure why this happens, but this limitation made listing the moves within Yosuke's trials difficult to do.

## Poison Damage in Combos
When counting the damage dealt within a combo, the damage dealt to a player by the status ailment of Poison is not factored into the damage dealt within a combo. Because of this characters that utilize the ailment to do a great deal of damage, namely Yosuke & Naoto, cannot use trials in which meeting a certain amount of damage is required to clear them. This isn't really an issue, but it's interesting to note nevertheless.

## Okizeme Combo Finishers
??

## Risette Live on Stage Demonstration Playback
Due to the way that Rise's SP move, Risette Live on Stage, is programmed there is no way to properly play back the move's rhythm game with a perfect score every time. As the move has three different sections with different mappings, a fixed section rotation, & no ability to force it to only play one section of the three. So, in the two trials that utilize this SP move, you'll find that it works with a one in three chance of playing with a perfect combo & the highest damage for the combo.