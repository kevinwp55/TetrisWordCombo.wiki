Welcome to the TetrisWordCombo wiki!

I've taken a classic retro game and added some gimmicks.

Each tretromino block contains a letter, to form words as you play the game. Comboing together words will award points and free up space.

Word bank is local at the moment.

Algorithm for word-search will flag blocks from left-to-right and top-to-bottom that forms words which exists in the word bank. This way, plural or compounds words can be combo'd into the score as well as words can exist in scoring a line. Once the search and flagging portion is completed, will proceed to remove the flagged blocks and adjust blocks for row drop.

Letters for each block are NOT random. Letters from real words in the word bank will be pushed into a Queue and then dequeued for every new block spawned. This way, it is easier to set up forming words.

Scores can be saved in a database, using MongoDB.

To-Do:
*Add sounds, music and background
*Add credits to main menu
*Minor bug fixes