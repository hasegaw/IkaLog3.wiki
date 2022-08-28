# scenes

## scenes proirity

Now we have enough Splatoon 3 footages to work with. We can try coding most of scenes, but would like to prioritize some scenes that allows us splitting the long footages to per-match files.  

### lobby_matched

* Detect completion of matchmaking (「バトルを開始します！」 / "Starting the battle" message）.
* This allows detecting true start-of-match timing.

### scoreboard

* Detect the scoreboard after a match.
* This allows detecting true end-of-match timing.





## in-game events

### game_go_sign

* Condition: The match actually started and the timer started counting.
* Detection of the timing allows us detecting team colors, number of players, and weapon types eventually.

### game_dead

* Condition: The player is dead, and counting down until respawn.
* Port existing scenes from spl1/spl2
* The detection allows cause-of-detection, and gathering its training data automatically.

### inkling_tracker

* We would like to peform weapon detection because it is useful to detect subweapon & special.

### game_finish

* port existing scenes from spl1/spl2

### game_map

* Needs implementation

### game_kill

* port existing scenes from spl1/spl2

### special_weapon_activation

* Need different approach from spl1/spl2. pending
* Prequisties: in-game weapon detection, and accurate inkling state detection
* 

### special_gauge

* Try porting existing implementation

### low_ink

* port existing scenes from spl1/spl2



