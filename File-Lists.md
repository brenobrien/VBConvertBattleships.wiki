# File lists with Folders
/battleships/


	build.sh - Builds Program
	clean.sh - Cleans Bin
	run.sh - Runs Program
	contributors.txt - List of contributors
	out.txt - Compiler output
	README.md - README
	/bin
	/lib
		/godly
			libSGSDK.dylib - MACOSX Related
		/mac
			libSGSDK.dylib - MACOSX Related
		/sdl13
			libSGSDK.dylib - MACOSX Related
		/win
			jpeg.dll - WINDOWS DLL FILE
			libfreetype-6.dll - WINDOWS DLL FILE
			libogg-0.dll - WINDOWS DLL FILE
			libpng12-0.dll - WINDOWS DLL FILE
			libpng13.dll - WINDOWS DLL FILE
			libtiff-3.dll - WINDOWS DLL FILE
			libvorbis-0.dll - WINDOWS DLL FILE
			libvorbisfile-3.dll - WINDOWS DLL FILE
			mikmod.dll - WINDOWS DLL FILE
			ogg.dll - WINDOWS DLL FILE
			SDL.dll - WINDOWS DLL FILE
			SDL_gfx.dll - WINDOWS DLL FILE
			SDL_image.dll - WINDOWS DLL FILE
			SDL_mixer.dll - WINDOWS DLL FILE
			SDL_net.dll - WINDOWS DLL FILE
			SDL_ttf.dll - WINDOWS DLL FILE
			SGSDK.dll - WINDOWS DLL FILE
			smpeg.dll - WINDOWS DLL FILE
			swingame.rc
			zlib1.dll - WINDOWS DLL FILE
		cygpath
		SwinGame.dll - WINDOWS DLL FILE
		SwinGame.dll.mdb
	/Resources
		/animation
			splash.txt - SwinGame Splash
			startup.txt - SwinGame Splash Screen Start Up
		/bundles
			FileDialog.txt
			splash.txt - loads resources used by splash screen
		/fonts
			arial.ttf - Program Fonts
			cour.ttf - Program Fonts
			ffaccess.ttf - Program Fonts
			maven_pro_regular.ttf - Program Fonts
		/images
			.png [x28] - Various images for Battleships
			.jpg [x5] - Various Images for battleships
		/panels
			FileDialog.txt
		/sounds
			error.wav - Error Sounds
			hit.wav - Battleships hit sound
			horrordrone.mp3
			lose.wav - Battleship lose sound
			sink.wav - Battleship sink sound
			SwinGameStart.ogg - Swingame Start OGG
			SwinGameStart.wav - Swingame Start WAV
			watershot.wav - Battleships Waterhit
			winner.wav - Battleships winner WAV
		highscores.txt - Retains highscores
		SwinGame.ico - Swingame Icon
		SwinGame.icns
	/src
		/Model
			AIHardPlayer.vb - AI Hard Setting
			AIMediummPlayer.vb - AI Medium Setting
			AIOption.vb - Ability to set AI
			AIPlayer.vb - AI Player 
			AttackResult.vb - Gives result after shot
			BattleShipsGame.vb - Main Game Control
			Direction.vb - Direction Ship can be oriented
			ISeaGrid.vb - Read only interface of grid
			Player.vb - Player settings including own grid and an enemy grid
			ResultOfAttack.vb - Gives result of attack
			SeaGrid.vb - Grid upon ships are deployed
			SeaGridAdapter.vb - Changes grid to add ships where water should be and masks positions.
			Ship.vb - Ship Details
			ShipName.vb - Names all ships in game
			Tile.vb - has Details about each tile on grid
			TileView.vb - Visible values for tile
		DeploymentController.vb - Controls players actions in deployment phase
		DiscoveryController.vb - Controls handled for battle phase.
		EndingGameController.vb - controls for end of game
		GameController.vb - Controlling game, managing user input and displaying current state of game
		GameLogic.vb - Loads and intiates game.
		GameResources.vb - Loads game resources
		GameState.vb - Represents state of game
		HighScoreController.vb - Controls and displays highscores
		MenuController.vb - controls and draws user interface from menus in the game
		UtilityFunctions.vb - Utility and drawing for mouse
	/tmp