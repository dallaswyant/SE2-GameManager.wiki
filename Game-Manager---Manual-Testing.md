#  **Manual Test**

***

## **User Login**
1)	User opens application
2)	User clicks login
3)	In-Progress game list view appears
4)	User clicks logout
5)	Login menu appears
6)	User exits application

### _User exits before login_
* _2A) User exits application_

### _User exit before logout_
* _3B) User exits application_

### _User login again_
* _4C) User clicks login_
* _5C) User exits application_

## **User In-Progress Game**
1)	User selects one of the preloaded games
2)	Preloaded game menu opens
4)	User selects a preloaded player
5)	User increases points
5)	Players points value increase
6)	User clicks return to game list
6)	In-Progress menu appears
7)	User clicks logout button application
8)	User exits application

### _User decreases points_
* _5A) User decreases points_
* _6A) User exits application_

### _User re-opens game_
* _7B) User selects same game_
* _8B) The game menu opens_
* _9B) User clicks return to game list_
* _10B) User exits application_

## **User Completed Game**
1)	User clicks Completed Games tab
3)	The completed tab opens
4)	User selects a completed game
4)	The complete game menu opens
5)	User clicks return to game list
5)	The user is returned to the completed games list
6)	User clicks logout
7)	User exits application

## **User creates New Game**
1)	User clicks New Game
3)	The new game creation menu opens
4)	User inputs Game Name
5)	User Selects point increment value
6)	User selects number of players
7)	User clicks Confirm & Add
7)	In-progress menu opens with new game on list
8)	User clicks logout
9)	User exits application

### _User does not input name_
* _4A) User clicks Confirm & Add_
* _5A) User clicks ok on error message_
* _6A) User tries to trick system by typing null in name_
* _7A) User clicks Confirm & Add_
* _8A) User sees game called null was created_
* _9A) User exits application_

### _User does not select increment_
* _5B) User selects number of players_
* _6B) User clicks confirm & Add_
* _7B) User sees default increment as one_
* _8B) User exits application_

### _User does not select number of player_
* _6C) User clicks Confirm & Add_
* _7C) User sees default number of players is one_
* _8C) User exits application_

### _User edits players_
* _7D) User selects a player_
* _8D) User double clicks player name_
* _9D) User inputs name_
* _10D) User hits enter key_
* 	_10D.2) User Does not hit enter_
* 	_11D.2) Value is not changed_
* _11D) User double clicks player score value_
* _12D) User inputs score value_
* _13D) User hits enter key_
* 	_13D.2) User does not hit enter_
* 	_14D.2) Value is not changed_
* _14D) User clicks Confirm & Add_
* _15D) User exits Application_

### _User Cancels_
* _4E) User clicks cancel_
* _5E) The In-Progress menu opens with no new game added_
* _6E) User exits application_

## **User In-Progress to Complete**
1)	User right clicks an In Progress Game
4)	User clicks Mark Game Completed
5)	User clicks the Completed Games tab
5)	The completed tab list now contains the game
6)	User clicks logout
7)	User exits application

### _User right clicks Completed Game_
* _3A) User right clicks completed game_
* _4A) Completed game stats are shown_
* _5A) User exits application_

### _User re-logs to check completed_
* _7B) User clicks login_
* _8B) User selects completed tab_
* _9B) The game is still on list_
* _10B) User exits application_

### _User right clicks but does not mark completed _
* _4C) User hits escape key or clicks off somewhere_
* _5C) The game is not marked complete_
* _6C) User exits application_

## **User adds player In-Progress**
1)	User selects an In-Progress game
1)	The in-Progress game menu is opened
4)	User clicks add player
4)	The add player menu is opened
5)	User inputs name
6)	User inputs points
7)	User clicks confirm
7)	The new player is added to the game
8)	User returns to game list
9)	User clicks logout
10)	User exits application

### _User does not input name_
* _5A) User does not input name_
* _6A) User inputs points_
* _7A) User cannot click confirm_

### _User does not input points_
* _6B) User does not input points_
* _7B) User clicks confirm_
* _8B) Player is set to 0 points by default_

### _User clicks cancel_
* _7C) User clicks cancel_
* _8C) Window is closed and no player is added_

## **User edits In-Progress player**
1)	User selects an In-Progress game
1)	The in-progress game menu opens
4)	User right clicks existing player
5)	User clicks edit player
5)	The edit player menu opens
6)	User inputs player name
7)	User inputs points
8)	User clicks confirm
8)	The in-progress edited player is now edited
9)	User returns to game list
10)	User logouts
11)	User exits application

### _User does not change name_
* _6A) User does not input name_
* _7A) User clicks confirm_
* _8A) Name is not changed_

### _User does not change points_
* _7B) User does not input points_
* _8B) User clicks confirm_
* _9B) Points are not changed_

### _User clicks delete_
* _6C) User clicks delete_
* _7C) Player is deleted from game_

### _User clicks cancel_
* _8D) User clicks cancel_
* _9D) Nothing is changed_




