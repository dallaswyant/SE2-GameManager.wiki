# Acceptance Tests
* Given that I am in a game, When I add a player, Then the player is added to the game
* Given that I add more than 8 players, When I attempt to add a player, Then I should get notified that the game is full
* Given that I have a full game,, When I add a player, Then I should get notified that the game is full
* Given that I have less than 8 players, When I add a player , Then I the player is added to the game
* Given that the player is in the game, When I add a point, Then the player’s point(s) gets incremented by 1
* Given that I the player is in the game, When I remove a point, Then the player’s point(s) gets decremented by 1
* Given that the game is playing, When I add a player, Then the player is added to the game
* Given that the game is ending, When I add a player, Then the player cannot be added
* Given that the game is playing, When I remove a player, Then the player is removed from the game
* Given that I am in a game, When I pause the game, Then my data is saved in the current state/frame
* Given that I am out of the game,, When I attempt to pause, Then I should get notified that I am not in a game
* Given that I comeback, When I unpause the game, Then I am returned to the previous state/frame that I left it in
* Given that I don’t comeback, When paused for too long, the game exits
* Given that I did not finish the game, When I pause and attempt to delete the game, Then I notified I have to finish the game
* Given that I finished the game, When paused and delete the game, all the stages of the game file is erased
* Given that the game is playing, When I attempt to switch games, Then the game is paused
* Given that the game is paused, When I switch a game, Then I am put into the last save state/frame of that game
* Given that a game is paused, When I attempt to switch to a deleted game, Then I get notified that the game is deleted
* Given that the game is paused, When I attempt to switch games and unpause the current game, Then all the games are paused
* Given that the game is playing, When the player(s) score gets incremented or decremented, Then the game updates the system whose current lead
* Given that the game is playing, When players score is tied , Then the system is updated to tie score
* Given that a game is playing, When I pause the game , Then the system gets update of the current lead or tie
* Given that the game is playing, When all players scores are tied, Then the system gets updated to tie
* Given that the game is playing, When I check the score, Then I get notified of the current lead or tie
* Given that the game is paused, When I check the score, Then  I am notified of the current lead or tie
* Given that a game is playing, When I am in the lead, Then I get notified that I am currently winning
* Given that the game is finishing, When the player score get the highest score, Then the game manager ends the game
* Given that the player scores the highest score, When the game is finished, that player is declared the winner
* Given that the game has a winner, When the winner is declared, Then the system saves the winner’s score
* Given that the game is finishing, When no player has points, Then the system declares no winner
* Given that the game is finished, When all the players are tied, Then I a replay option appears

