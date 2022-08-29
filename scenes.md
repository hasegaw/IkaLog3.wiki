# scenes

## scenes proirity

Now we have enough Splatoon 3 footages to work with. We can try coding most of scenes, but would like to prioritize some scenes that allows us splitting the long footages to per-match files.  

### lobby_matched

* Detect completion of matchmaking (「バトルを開始します！」 / "Starting the battle" message）.
* This allows detecting true start-of-match timing.
* no technical challenges

### scoreboard

* Detect the scoreboard after a match.
* This allows detecting true end-of-match timing.

* Milestone 1 (done)
    * Detect (A) button in yellow
* Milestone 2
    * More accurate detector
    * detailed reading: support of tri-colors
    * Need to support 2:2:4, 2:4:2, 4:2:2 players format
    * crop right line image of table -> k means by 3 or 4 centroids -> determine hue# of each team -> determine top of each table
    * Need re-work if the code is hard-coded for 2 squads mode, so consider tri-color scoreboard at the design of implementation


## in-game events

### game_go_sign

* Condition: The match actually started and the timer started counting.
* Detection of the timing allows us detecting team colors, number of players, and weapon types eventually.
* Required by: some of inkling_tracker tasks

### game_dead

* Condition: The player is dead, and counting down until respawn.
* Initial port from spl2 working
* Background of cause-of-death changed (dark, mono -> dark, colored) 
* The detection allows cause-of-detection, and gathering its training data automatically.
* no technical challenges; just allow black and yellow color in background
* Prequisties: game_map

### inkling_tracker

* We would like to peform weapon detection because it is useful to detect subweapon & special.
* Milestone 1: two teams battles
* Milestone 2: tricolor battles
* Milestone 3: in cause of some players missing

### game_map

* Needs implementation
* Required by: inkling_tracker
* Required by: game_dead (cause of death detection)
* spl2 implementation didn't have enough accuracy. Needs to rework

### game_finish

* port existing scenes from spl1/spl2
* no technical challenges

### game_kill

* port existing scenes from spl1/spl2
* no technical challenges

### special_weapon_activation

* Need different approach from spl1/spl2. pending
* Prequisties: in-game weapon detection, and accurate inkling state detection

### special_gauge

* Try porting existing implementation
* no technical challenges

### low_ink

* port existing scenes from spl1/spl2
* no technical challenges


