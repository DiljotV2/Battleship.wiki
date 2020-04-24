> Description:  Document the function of every file in the code base... Note unused or unnecessary files.

Directories are **bold/** and end with a forward slash, regular files do not; descriptions are in _italics._

# Top Level Outline
* **Resources/** _- non-code assets_
* **bin/** _- binary artifacts only -- should we remove this from the repo?_
* **doc/images/** _- I moved wiki images here, maybe not the right place_
* **lib/** _- contains the SwinGame SDK libraries for various platforms_
* **src/** _- source directory_
* README.md _- build instructions_
* build.sh _- build script_
* clean.sh _- removes all files from bin/ and tmp/_
* contributors.txt _- list of upstream contributors_
* out.log _- contains build log including errors_
* run.sh _- runs the platform-specific binary from bin/_

# **src/**
* **Model/**
  * AIHardPlayer.vb - _Code containing settings for CPU with hard settings._
  * AIMediumPlayer.vb - _Code containing settings for CPU with Medium settings._ 
  * AIOption.vb - _List for Different AI levels._
  * AIPlayer.vb - _Code Containing settings for CPU with easy settings_
  * AttackResult.vb - Code containing mechanism forgiving result after every shot made.
  * BattleShipsGame.vb - _This code has its major role of adding the two players and deploying their ships along with the ability of shooting and swapping the turns_
  * Direction.vb - _Contains list of ships directions_
  * ISeaGrid.vb - _contains code of readonly version of Grids allowing player the ability to see and attack the other player's grid_
  * Player.vb - _contains code for displayers own as well as enemy's in addition with granting the ability of deploying ships and checking destroyed ships_
  * ResultOfAttack.vb - _Contains a list of outcomes after an attack_
  * SeaGrid.vb - _Contains code for grid formation on which all ships are deployed._
  * SeaGridAdapter - _Contains code for changing tiles from sea tile to ship tile or vice versa_
  * Ship.vb - _Contains code embedding details of ship_
  * ShipName.vb - _list of ships name(type)_
  * Tile.vb - _contains code of tile and its details._
  * TileView.vb - _contains list of possible tile forms._


* DeploymentController.vb _- Deployment phase routines_
* DiscoveryController.vb _- Battle screen routines_
* EndingGameController.vb _- End screen routines_
* GameController.vb _- User input handling and state display routines_
* GameLogic.vb _- application entry point, contains_ ``Main()``
* GameResources.vb
* GameState.vb _- game state enum (state machine states, transitions are in ./*Controller.vb files)_
* HighScoreController.vb _- supposed to handle high score data, but seems to be broken_