				      GALACTIC CHESS III — Ultimate Cinematic Edition

					The five principles of a Jedi Chess Master:	
						- Patience: Never rush a move.
						- Awareness: Observe the entire battlefield.
						- Foresight: Think several moves ahead.
						- Discipline: Learn from every defeat.
						- Wisdom: Know when to attack and when to defend.

May your knights be fearless, your bishops wise, your rooks powerful, your queen victorious and your king protected forever.
				and the Force be with you to accomplish your chess mission !


THE AUTHOR OF THIS PROGRAM ACCEPTS NO GUARANTEE OR
LIABILITY FOR THE ACCURACY OF THE CONTENT AND ANY PERSONAL
INJURY OR PROPERTY DAMAGE RESULTING FROM
THE PROGRAM AND IMPLEMENTATION OF ITS FUNCTIONS !!!

					BUT AS THE LIFE SAYS : " NO RISK NO FUN ! "

Built for UBUNTU and other LINUX OS SYSTEMS (eventually it works for windows too, see below)


				
					INSTALLATION
					
		    YOU HAVE TO BE ONLINE ONLY WHILE INSTALLING THE GAME !
		    
chess-program.* file = the program-file e.g galactic3Dchess.zip you've choosen to install or open * = .deb or .zip or .exe or 
                       .png or txt

DOWNLOAD: go to www.github.com/robse23/3Dchess, click left side robse23/3Dchess, click the file you want to download 
          then click the upper right three point button, then Download ! Best to download and open the chess-program.png
          image first to see how the chess game looks like (screenshot with one of the pop up menu buttons clicked) 
          so you won't download and install "The cat in the bag ! :-) "


Requirements: Ubuntu / Linux, Python 3.12 and higher tested (lower python3 versions might work too), 
              Panda3D, python-chess, Stockfish (will be installed during installation mainly automatically)
              (You can download from the internet the Ubuntu.iso Image-File for free
              and install it as a standalone or alongside OS with free support and updates
              for years if you choose a LTS version of Ubuntu.Ubuntu comes with encryption and LVM option also.
              Desktop-; or Server Version is your choice)
             
             
             
Installing the chess-program.deb files:

1.) open terminal (e.g. STRG + ALT + T key combination)
2.) cd into file folder
3.) execute: sudo apt install ~/Downloads/chess-program.deb
Always write the whole pathway to the downloaded chess-program.deb file on the command line 
otherwise apt tries to find the .deb file in the internet universe where it can not find it !!!

If it still does not work try the pckg manager and/or apps-installer of your OS !!!

If it still does not work, just upload the chess-program.deb file to your AI, 
copy the whole error message into the chat, eventually including information about your hardware 
and ask her to make the chess-program.deb file installable and the game playable in your environment !!!
e.g: " Hello AI, imagine you would be a professional programmer. I want to install and play the uploaded 
program file but I got the following error message: ......... on my: your hardware information and OS.......
Could you make the uploaded programfile installable and the program playable for my environment, please ?"
Believe it or not. She will do the job, more or less supersonic, sucesssfully ! ;-)


Installing the chess-program.exe files (not tested):

Installation on Windows 10 or 11 (64-bit)
1. Download your preferred edition.
2. Double-click the .exe installer.
3. Allow the installer to download Python and the required libraries.
4. Wait for installation to complete.
5. Open Galactic Chess from the Windows Start menu.
The Windows installers use a console-based installation process and native Windows-compatible file-selection dialogs.

An internet connection and Windows Package Manager (WinGet) are required. Stockfish and FFplay must currently be installed separately and made available on the Windows PATH.

If it still does not work, just upload the chess-program.exe file to your AI, 
copy the whole error message into the chat, eventually including information about your hardware 
and ask her to make the chess-program.deb file installable and the game playable in your environment !!!
e.g: " Hello AI, imagine you would be a professional programmer. I want to install and play the uploaded 
program file but I got the following error message: ......... on my: your hardware information and OS.......
Could you make the uploaded programfile installable and the program playable for my environment, please ?"
Believe it or not. She will do the job, more or less supersonic, sucesssfully ! ;-)

             
             
Installing the chess-program.zip files: 
1.) unzip file 
2.) open terminal (e.g. STRG + ALT + T key combination)
3.) cd into the extracted folder or SECOND folder of the extracted one (depending on your unzip program)
4.) make install.sh and play.sh executable through command: 
    chmod +x install.sh
    chmod +x play.sh
5.) execute: ./install.sh to install game and all its requirements
6.) execute: ./play.sh to start and play the game 

You can ignore this message: 
Xlib:  extension "XFree86-DGA" missing on display ":0"
if the game works fine !

If it still does not work, just upload the chess-program.zip file to your AI, 
copy the whole error message into the chat, eventually including information about your hardware 
and ask her to make the chess-program.deb file installable and the game playable in your environment !!!
e.g: " Hello AI, imagine you would be a professional programmer. I want to install and play the uploaded 
program file but I got the following error message: ......... on my: your hardware information and OS.......
Could you make the uploaded programfile installable and the program playable for my environment, please ?"
Believe it or not. She will do the job, more or less supersonic, sucesssfully ! ;-)


If you have all python3 requirements (see above) already installed on your OS:
python3 galactic_chess.py 
command to start the game from cml inside the extracted folder works also, 
eventually on windows too (not tested).


						MANUAL OF THE GAME

Piece-Controls: click on figure-square and target-square to move the figure 
		or 
	        click and drag from figure-square to target-square 

Board-Controls:mouse wheel or equivalent command to zoom (see manual of your PC, Laptop or Notebook)
	       or use the Zoom +/- Buttons on the right side-bar,
	       middle tap-click and drag to move board,   
	       right tab-click and drag to tilt 
	       arrows left/right rotate, 
	       Home key or equivalent key combination  
	       (see manual of your PC, Laptop or Notebook)
	       to reset the boards position to start up position

BUTTONS RIGHT SIDE-BAR : 

Stockfish v (by default): choose your opponent
POP-UP MENU: Stockfish, AI, 2 Players

Easy v (by default): choose your playing level
POP-UP MENU: Easy, Medium, Hard

Queen v (by default): choose your exchange figure
POP-UP MENU:Queen, Rook, Bishop, Knight

Board v (SPACE by default): choose your environment, board and its pieces
POP-UP MENU: Death Star with Star-Wars-Pieces and Board , Hoth same Pieces and Board , Tatooine same Pieces and Board , 
Endor same Pieces and Board, Walnut traditional Pieces and Board, SPACE chess in the Space with traditional but 
different coloured Pieces and Board, HYPERSPACE with traditional but different coloured Pieces and Board.

Cinematic v (by default): choose your Fps (Picture Frames per Second) for Display performance
POP-UP MENU: Fast, Cinematic, Ultra
(Graphics profiles change particle density, fog and antialiasing request; automatic
fallback after sustained low FPS. No guaranteed FPS or resolution changes.)

Jedi v (by default): choose in what way the chess engine should play against you 
                     e.g. Rebel plays unpredictable without a habit to be recognized 
POP-UP MENU: Jedi , Sith, Commander, Rebel

NEW : start a New Chess Game

Undo : undo as much moves as you click on this button until the start of the game 

Pause: pause the game

Save PGN: save the actual chess game

Load PGN: open a saved game

Flip : flips the board (turns the opposite players side to you)

Hologram (click on click off etc.) : not for Walnut and SPACE and HYPERSPACE environment

Clips : which videos you have saved

Assign clip: assign and save videos for your moves and piecess
             (opens an editor: enter UCI move (e2e4, e7e8q) and existing video path;
              empty path removes assignment. Video uses ffplay. No official media because
              of Copyrights included)


Analyse: requests a one-second Stockfish analysis of your actual chess game situation

Camera (by default ON) :  ON The camera automatically changes its viewing angle during cinematic captures for 
                          a more dramatic effect.
                          OFF The camera retains its current viewing angle during captures.

Zoom + : enlarge the board and pieces

Zoom - : decrease the board and pieces

Unlimited v (by default) : choose your playing time
POP-UP MENU: Unlimited, 5 min, 10 min, 15 min, 20 min, 30 min

HINTS (by default on) : will give you hints where to be allowed to go
                       (press H or click HINTS ON/OFF to toggle green legal destination squares immediately. 
                       The selected square remains cyan; move validation is unchanged.)

OFFER DRAW : offer your opponent the draw
            (D or OFFER DRAW. Two-player confirmation; computer uses built-in positional evaluation 
            (including Stockfish mode).Clocks pause during confirmation. New or Undo clears draw.)

CAPTURE OFF (by default): toggle on and off the capture animations

Music (click on click off etc.): background music whilst playing

ADD MUSIC : add your background music for playing from your PC

ADD PICS (walnut environment only): add up to 4 private pictures to the 4 frames of the wall

REMOVE PICS (walnut environment only): remove your pictures from the frames



TIMER DISPLAY: upper-left corner
R = Rebels, E = Empire; > marks the side to move. 
Clocks start automatically, stop during animations, videos and Pause. Undo restores the recorded pre-move times and pauses play. GARDE means the side-to-move queen is attacked (CHECK takes priority). Timeout stops play; New restarts.

QUIT the game and CLOSE the window immediately with the ESC key

							THE BEST

						The chess game is for free !

If you want to extend, exchange or reduce the features or change the configuration of the game just load the galactic_chess.py
file up to your AI and ask her for doing it.

For example: Hello. Imagine you would be a professional programmer, could you extend the uploaded program file
             to warn me if time is running out soon.......please ?
OR 
             
Open the galactic_chess.py file in your editor and do it yourself ;-) 

PS: Even if something does not work, just upload it to your AI and ask her e.g to match the program better for
    your hardware ! OR.... ;-)


