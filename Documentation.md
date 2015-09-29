###DeploymentController.vb
	*Has overall summary for the class as a whole

	*Sufficient summary for HandleDeploymentInput()
	*Sufficient summary for DoDeployClick()
	*Sufficient summary for DrawDeployment()
	*Sufficient summary for GetShipMouseIsOver()
All methods and functions have adequate documentation and class documentation is fine.	

###DiscoveryController.vb
	*Has overall summary for the class as a whole
	*Sufficient summary for HandleDiscoveryInput()
	*Sufficient summary for DoAttack()
	*Sufficient summary for DrawDiscovery()
All methods and functions have adequate documentation and overall class documentation is fine.
	
###EndingGameController.vb
	*Has overall summary for the class as a whole
	*Sufficient summary for DrawEndOfGame()
	*Sufficient summary for HandleEndOfGameInput()
All methods and functions have adequate documentation and overall class documentation is fine.

###GameController.vb
There’s a lot more in-line documentation in this code than previous files. This could be something to improve on overall. Most others just have summaries of the methods, which is fine, but this file explains a lot of things line-by-line.

	*Has overall summary for class as a whole
	*Summary of CurrentState() property
	*Summary of HumanPlayer() property
	*Summary of ComputerPlayer() property
        *Sufficient summary for StartGame()
        *Sufficient summary for EndGame()
        *Sufficient summary for GridChanged()
        *No summary/documentation for PlayHitSequence()
        *No summary/documentation for PlayMissSequence()
        *Sufficient summary for AttackCompleted()
        *Sufficient summary for EndDeployment()
        *Sufficient summary for Attack()
        *Sufficient summary for AIAttack()
        *Sufficient summary for CheckAttackResult()
        *Sufficient summary for HandleUserInput()
        *Sufficient summary for DrawScreen()
        *Sufficient summary for AddNewState()
        *Sufficient summary for SwitchState()
        *Sufficient summary for EndCurrentState()
        *Sufficient summary for SetDifficulty()

###GameLogic.vb
Doesn’t have any overall class documentation. Could help to say that this is the main class that everything is based off. It’s somewhat understandable because it’s just Main() however it could definitely help someone skimming over the files

No summary for Main() however it has in-line documentation explaining each part of it.

###GameResources.vb
Doesn’t have any overall class documentation.
No summary for LoadFonts(), LoadImages(), LoadSounds() or LoadMusic(). Fairly understandable considering the          self-explanatory nature of the methods. Has some in-line documentation explaining certain things it’s loading, however.

        *Sufficient summary for GameFont()
        *Sufficient summary for GameImage()
        *Sufficient summary for GameSound()
        *Sufficient summary for GameMusic()
        *No summary for declaring new variables
        *Sufficient summary for LoadResources()
        *No summary for ShowLoadingScreen()
        *No summary for PlaySwinGameIntro()
        *No summary for ShowMessage()
        *No summary for EndLoadingScreen()
        *No summary for NewFont()
        *No summary for NewImage()
        *No summary for NewTransparentColorImage()
        *No summary for NewTransparentColourImage()
        *No summary for NewSound()
        *No summary for NewMusic()
        *No summary for FreeFonts()
        *No summary for FreeImages()
        *No summary for FreeSounds()
        *No summary for FreeMusic()
        *No summary for FreeResources()

###GameState.vb
	*Has overall summary of the class
        *Has proper summary documentation for every single part of the enumeration

###HighScoreController.vb
	*Has overall summary of the class
	*Proper summary of the Score struct
	*Proper summary of the CompareTo function
	*Sufficient summary for LoadScores()
	*Sufficient summary for SaveScores()
	*Sufficient summary for DrawHighScores()
	*Sufficient summary for HandleHighScoreInput()
	*Sufficient summary for ReadHighScore()

###MenuController.vb
	*Has overall summary of the class
	*Has summary of _menuStructure, though I don’t know what it actually is.
	*Sufficient summary for HandleMainMenuInput()
	*Sufficient summary for HandleSetupMenuInput()
	*Sufficient summary for HandleGameMenuInput()
	*Sufficient summary for HandleMenuInput() function
	*Sufficient summary for DrawMainMenu()
	*Sufficient summary for DrawGameMenu()
	*Sufficient summary for DrawSettings()
	*Sufficient summary for DrawButtons()
	*Sufficient summary for IsMouseOverButton()
	*Sufficient summary for IsMouseOverMenu()
	*Sufficient summary for PerformMenuAction()
	*Sufficient summary for PerformMainMenuAction()
	*Sufficient summary for PerformSetupMenuAction()
	*Sufficient summary for PerformGameMenuAction()

###UtilityFunctions.vb
	*Has overall summary of the class
	*No summary at all for the variables created for the class
	*Sufficient summary for IsMouseInRectangle()
	*Sufficient summary for DrawField()
	*Sufficient summary for DrawSmallField()
	*Sufficient summary for DrawCustomField()
	*Sufficient summary for Message()
	*Sufficient summary for DrawMessage()
	*Sufficient summary for DrawBackground()
	*No summary for AddExplosion()
	*No summary for AddSplash()
	*No summary for _Animations list
	*No summary for AddAnimation()
	*No summary for UpdateAnimations()
	*No summary for DrawAnimations()
	*No summary for DrawAnimationSequence()

###AIHardPlayer.vb
	*Has overall summary for the class
	*Sufficient summary for Target class
	*Sufficient summary for ShotAt() property
	*Sufficient summary for Source() property
	*No summary for New()
	*Sufficient summary for SameRow() property
	*Sufficient summary for SameColumn() property
        *Sufficient summary for AIStates enumeration and all members of the enumeration
        *Another New() method with no documentation
        *Sufficient summary for GenerateCoords()
        *Sufficient summary for TargetCoords()
        *Sufficient summary for SearchCoords()
        *Sufficient summary for ProcessShot()
        *Sufficient summary for ProcessDestroy()
        *Sufficient summary for RemoveShotsAround()
        *Sufficient summary for ProcessHit()
        *Sufficient summary for ReOrderTargets()
        *Sufficient summary for MoveToTopOfStack()
        *Sufficient summary for AddTarget()

###AIMediumPlayer.vb
	*Has overall class summary
	*Sufficient summary for AIStates enumeration
	*No summary for New() method
	*Sufficient summary for GenerateCoords()
	*Sufficient summary for TargetCoords()
	*Sufficient summary for SearchCoords()
	*Sufficient summary for ProcessShot()
	*Sufficient summary for AddTarget()

###AIOption.vb
	*Overall class summary
	*Documentation of each member of the enumeration

###AIPlayer.vb
	*Has overall class summary
	*Sufficient summary for Location class
	*Sufficient summary for Row() property
	*Sufficient summary for Column() property
	*Sufficient summary for New()
	*Sufficient summary for Operator  =
	*Sufficient summary for Operator <>
	*No summary for second New() method
	*Sufficient summary for GenerateCoords()
	*Sufficient summary for ProcessShot()
	*Sufficient summary for Attack()
	*Sufficient summary for Delay()
	
###AttackResult.vb
	*Has overall class summary
	*Sufficient summary for Value() property
        *Sufficient summary for Ship() property
        *Sufficient summary for Text() property
        *Sufficient summary for Row() property
        *Sufficient summary for Column() property
        *Sufficient summary for New() method
        *Sufficient summary for other New() method
        *Sufficient summary for ToString() function


###BattleShipsGame.vb
	*Has overall class summary
	*Sufficient summary of AttackCompletedHandler() delegate
	*Sufficient summary of AttackCompletedHandler() event
	*No summary of _players(2) array declaration
	*No summary of _playerIndex integer declaration
	*Sufficient summary of Player() property
	*Sufficient summary of AddDeployedPlayer() method
	*Sufficient summary of CompleteDeployment() method
	*Sufficient summary of Shoot() function
	
###Direction.vb
	*Has overall class summary
	*Sufficient summary of all members of Direction enum

###ISeaGrid.vb
	*Has overall class summary	 
	*No summary of Width() property
	*No summary of Height() property
	*Sufficient summary of Changed event
	*Sufficient summary of Item property
	*Sufficient summary of HitTile function

###Player.vb 
	*Has overall class summary
	*Sufficient summary of Game() property
	*Sufficient summary of Enemy() property
	*No summary for New() method
	*Sufficient summary for EnemyGrid() property
	*Sufficient summary for PlayerGrid() property
	*Sufficient summary for ReadyToDeploy() property
	*Sufficient summary for IsDestroyed() property
	*Sufficient summary for Ship() property
	*Sufficient summary for Shots() property
	*Sufficient summary for Hits() property
	*Sufficient summary for Missed() property
	*No summary for Score() property
	*Sufficient summary for GetShipEnumerator() function
	*Sufficient summary for GetEnumerator() function
	*Sufficient summary for Attack() function
	*Sufficient summary for Shoot() function
	*No summary for RandomizeDeployment() method
	

###ResultOfAttack.vb
	*Has overall class summary
	*Documentation of each member of the enumeration

###SeaGrid.vb 
	*Has overall class summary

###SeaGridAdapter.vb
	*Has overall class summary

###Ship.vb
	*Has overall class summary

###ShipName.vb
	*Has overall class summary

###Tile.vb
	*Has overall class summary

###TileView.vb 
	*Has overall class summary
