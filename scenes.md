# scenes

## scenes proirity

Now we have enough Splatoon 3 footages to work with. We can try coding most of scenes, but would like to prioritize some scenes that allows us splitting the long footages to per-match files.  

### lobby_matched

* Condition: Detect completion of matchmaking (「バトルを開始します！」 / "Starting the battle" message）.
* Note: This allows detecting true start-of-match timing.
* no technical challenges expected
* Milestone 1 (done)
    * Implement in JP
* Milestone 2
    * Implement in more languages

### result_judge

* Condition: Detect WIN / LOSE
* Detection: Paint% etc, screenshot timing
* Port spl1 code
* Milestone 1
    * Track the scene
    * Implement in JP
* Milestone 2
    * Implement in more languages
    * Data detection
* Provides: Result scenes tracking


### scoreboard

* Condition: Detect the scoreboard after a match.
* Detection: Screenshot timing, TBD
* Note: This allows detecting true end-of-match timing.
* Note: s3s integration would be alternative for this scene
* Milestone 1 (done)
    * Detect (A) button in yellow (partically done in lobby_matched)
    * Implement in JP
* Milestone 2
    * More accurate detector
    * detailed reading: support of tri-colors
    * Need to support 2:2:4, 2:4:2, 4:2:2 players format
    * crop right line image of table -> k means by 3 or 4 centroids -> determine hue# of each team -> determine top of each table
    * Need re-work if the code is hard-coded for 2 squads mode, so consider tri-color scoreboard at the design of implementation

## in-game events

### Timer
* Condition: In-game timer is shown
* Detection: Time value (M:SS) and "overtime"
* Note: Spl2 Timer code may be reusable
* Milestone 1: (done)
    * Detect center timer.
* Milestone 2: (done partially)
    * Read Timer Value.
    * Tri-Color Timer choorinates support.
* Milestone 3:
    * "overtime" detection
* Provides: In-game state tracking
* Provides: Game start timing detection
* Issue: Confusion in lobby (tri-color timer detection)

### game_beginning (done)

* Condition: The timer is detected with initial value of 3:00 or 5:00.
* Detection: Relies on Spl3GameTimer events
* Provides: Game start timing detection
* event: on_game_beginning
* Depends on Spl3GameTimer accuracy.


### game_go_sign

Replacement by game_beginning possible.

* Condition: The match actually started and the timer started counting.
* Detection: Detection of the timing allows us detecting team colors, number of players, and weapon types eventually.
* event: on_game_gosign
* Required by: some of inkling_tracker tasks
* Provides: Game start timing detection
* Provides: In-game state tracking

### game_dead

* Needs update
* Condition: The player is dead, and counting down until respawn.
* Detection: Timing of death
* event: on_game_dead
* The detection allows cause-of-detection, and gathering its training data automatically.
* Milestone 1 (done)
    * Initial port from spl2 working, but low accuracy
    * Background of cause-of-death changed (dark, mono -> dark, colored) 
    * ja_JP mask (from spl2)
* Milestone 2
    * Rework accuracy. More better method for "Respawn in ..." Dark/Yellow Background
    * Rework cause_of_death background filter.
    * Need neural network approach? or something new?
* Prequisties: game_map (for accuracy)
* Prequisties: List of weapons available in Spl3 - for managing cause_of_detail ML model

### game_dead: cause_of_death

* Needs update
* event: on_game_dead
* Detection: cause of death
* In Splatoon 3:
    * In some cases respawn is too fast. (less than 2 seconds) - less chances to get cause_of_death images
    * Bounding box may differ by cause_of_death.
    * cause_of_death ML model for Spl2 can be the baseline of development. ja_JP model for spl2 is available
* Approach in IkaLog3:
    * Decide cause of death bounding box by IKALOG_LANG
    * Allow more than one bounding box for IKALOG_LANG
    * Tie cause_of_death with specific bounding box (to reduce confusion)
    * Confirm with NN-based one shot classification (to reduce confusion)

### team_colors

* Condition: detect (number of teams and) team colors at on_game_beginning.
* event: on_game_team_colors_detected
* Prequisties: on_game_beginning (as timing of detection)
* Prequisties: on_game_timer, on_lobby_matching (to filter false-positive events)

### (weapons detection)

* Condition: detect weapons at on_game_beginning (or on_game_team_colors_detected)
* event: TBD
* on_game_team_colors_detected should be useful to decide weapon (inkling) ROIs
* Gather weapon image patches, build ML models for classification.

### inkling_tracker: others

* Condition:
* Detection: inklings alive/dead/absent
* Challenges:
    * non-tri-color: Animation makes harder to detect.
    * tri-color: Needs specific detection codes?
    * cram blitz: # of crams would prevent the detection. 


### game_map

* Condition: The player opened the stage map while the match.
* Note: spl2 implementation didn't have enough accuracy. Needs rework
* Required by: inkling_tracker
* Required by: game_dead (cause of death detection)


### game_finish

* Condition: The match finished (GAME!) and the match results will show up
* In Splatoon 3:
    * WIPEOUT message would cover some area of the screen
* event: on_game_finish
* port existing scenes from spl2
* no technical challenges expected
* Provides: Result scenes tracking


### game_kill

* Condition: The player splatted someone
* event: on_game_kill
* Note: Rename event name from kill to "splat" or something?
* port existing scenes from spl1/spl2
* Milestone 1: detect single game_kill event (done)
* Milestone 2: detect game_kill combos
    * Need X coordinates update
* no technical challenges expected


### special_weapon_activation

* Condition: someone activated specials.
* Need different approach from spl1/spl2. pending
* Prequisties: in-game weapon detection, and accurate inkling state detection


### special_gauge

* event: on_game_special_gauge_update
* Try porting existing implementation
* no technical challenges expected

### ranked_battle_events

* event: on_game_(splatzone|towercontrol|cramblitz|rainmaker|ranked)_*
* Condition: Rank event message detected.
* Prequiesties: Game intro detection (to decide which masks to be activated)


### low_ink

* event: game_low_ink
* port existing scenes from spl1/spl2
* no technical challenges expected


### game_start

* Condtion: Start of the match.
* Detection: Stage and Match type 
* event: on_game_start
* Required by: Ranked match battles


## lobby


### public lobby (based on world premiere)

* Condition: In matchmaking / matchmaking has done 
* event: on_lobby_matching
* event: on_lobby_matched
* event: on_lobby_matching_canceled
* Milestone 1 (done)
    * minimum implementation: lobby_matching, lobby_matched, lobby_matching_canceled
    * ja_JP mask
* Milestone 2
    * Additional matchmaking status (TBD)
    * Accuracy
    * localization

### private lobby

* Condition: TBD
* Nintendo twitter uneviled private lobby image https://twitter.com/SplatoonJP/status/1564176781791219712
* Looks like similar to traditional implementation
* Required by: spectator mode
* Low (or independent) priority

### ranked match lobby

* TBD
