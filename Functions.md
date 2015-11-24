/*
***********************************************************************
  setPlayer: sets the player for a target that has no player assigned
***********************************************************************
*/
void setPlayer(int targetNumber);

/*
***********************************************************************
  oneSecondOver: Called after every second gets over
                 Reduces time in a target. 
                 If target is for no player 
                  then setPlayer for that target
  
  @Kanishk : This function does not set score                  
***********************************************************************
*/
void oneSecondOver();

/*
***********************************************************************
  activateTarget: To pick a target and set a player to it
***********************************************************************
*/
void activateTarget(int targetNumber, unsigned char player);

/*
***********************************************************************
  targetHit: Called when a target has been hit
             The function will distribute score and reset to 0
***********************************************************************
*/
void targetHit(int targetNumber);

/*
***********************************************************************
  targetInit: Initializes the target to a maxScore and sets current score
              as 0 and sets player number to none
***********************************************************************
*/
void targetInit(Target *myTarget, unsigned char targetMaxScore);

/*
***********************************************************************
  startGame: Starts the game by setting corresponding flags and carrying
             out other relevant actions
***********************************************************************
*/
void startGame(void);

/*
***********************************************************************
  stopGame: Stops the game by setting corresponding flags and carrying
            out other relevant actions
***********************************************************************
*/
void stopGame(void);