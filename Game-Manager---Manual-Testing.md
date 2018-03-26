### Manual Test

## User Login
1. User opens application
2. User clicks login
3. User clicks logout
4. User exits application

# __User exits before login__
_2A) User exits application_
__User exit before logout__
_3B) User exits application_
_User login again_
_4C) User clicks login_
_5C) User exits application_

User In-Progress Game
1)	User opens application
2)	User clicks the login button
3)	User selects one of the preloaded games
4)	User selects a preloaded player
5)	User increases points
6)	User clicks return to game list
7)	User clicks logout button application
8)	User exits application
User decreases points
5A) User decreases points
6A) User exits application
User re-opens game
7B) User selects game 
8B) User clicks return to game list
9B) User exits application

User Completed Game
1)	User opens application
2)	User clicks the login button
3)	User clicks Completed Games tab
4)	User selects a completed game
5)	User clicks return to game list
6)	User clicks logout
7)	User exits application

User creates New Game
1)	User opens application
2)	User clicks login
3)	User clicks New Game
4)	User inputs Game Name
5)	User Selects point increment value
6)	User selects number of players
7)	User clicks Confirm & Add
8)	User clicks logout
9)	User exits application
User does not input name
4A) User clicks Confirm & Add
5A) User clicks ok on error message
6A) User tries to trick system by typing null in name
7A) User clicks Confirm & Add
8A) User sees game called null was created
9A) User exits application
User does not select increment
5B) User selects number of players
6B) User clicks confirm & Add
7B) User sees default increment as 1
8B) User exits application
User does not select number of player
6C) User clicks Confirm & Add
7C) User sees default number of players is one
8C) User exits application
User edits players
7D) User selects a player
8D) User double clicks player name
9D) User inputs name
10D) User hits enter key
	10D.2) User Does not hit enter
	11D.2) Value is not changed
11D) User double clicks player score value
12D) User inputs score value
13D) User hits enter key
	13D.2) User does not hit enter
	14D.2) Value is not changed
14D) User clicks Confirm & Add
15D) User exits Application
User Cancels
4E) User clicks cancel
5E) User exits application

User In-Progress to Complete
1)	User opens application
2)	User clicks login
3)	User right clicks an In Progress Game
4)	User clicks Mark Game Completed
5)	User clicks the Completed Games tab
6)	User clicks logout
7)	User exits application
User right clicks Completed Game
3A) User right clicks completed game
4A) Completed game stats are shown
5A) User exits application
User re-logs to check completed
7B) User clicks login
8B) User selects completed tab
9B) User exits application
User right clicks but does not mark completed 
4C) User hits escape key or clicks off somewhere
5C) User exits application

User adds player In-Progress
1)	User opens application
2)	User clicks login
3)	User selects an In-Progress game
4)	User clicks add player
5)	User inputs name
6)	User inputs points
7)	User clicks confirm
8)	User returns to game list
9)	User clicks logout
10)	User exits application
User does not input name
5A) User does not input name
6A) User inputs points
7A) User cannot click confirm
User does not input points
6B) User does not input points
7B) User clicks confirm
8B) Player is set to 0 points by default
User clicks cancel
7C) User clicks cancel
8C) Window is closed and no player is added

User edits In-Progress player
1)	User opens application
2)	User clicks login
3)	User selects an In-Progress game
4)	User right clicks existing player
5)	User clicks edit player
6)	User inputs player name
7)	User inputs points
8)	User clicks confirm
9)	User returns to game list
10)	User logouts
11)	User exits application
User does not change name
6A) User does not input name
7A) User clicks confirm
8A) Name is not changed
User does not change points
7B) User does not input points
8B) User clicks confirm
9B) Points are not changed
User clicks delete
6C) User clicks delete
7C) Player is deleted from game
User clicks cancel
8D) User clicks cancel
9D) Nothing is changed




