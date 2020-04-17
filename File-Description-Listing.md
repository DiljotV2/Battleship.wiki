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
* DeploymentController.vb _- Deployment phase routines_
* DiscoveryController.vb _- Battle screen routines_
* EndingGameController.vb _- End screen routines_
* GameController.vb _- User input handling and state display routines_
* GameLogic.vb _- application entry point, contains_ ``Main()``
* GameResources.vb
* GameState.vb _- game state enum (state machine states, transitions are in ./*Controller.vb files)_
* HighScoreController.vb _- supposed to handle high score data, but seems to be broken_