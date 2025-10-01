<h1>3D Minesweeper</h1>
<p>This project is a new take on the classical <a href="https://en.wikipedia.org/wiki/Minesweeper_(video_game)">Minesweeper</a> game, extending it to 3 dimensions. As a result, the program displays the 3 dimensions using multiple 2D fields which are adjacent in the 3rd dimension.</p>
<h2>1. Setup</h1>
<p>This code was tested on a Windows 11 machine, using Python 3.12.6 and Pygame 2.6.1</p>
<h3>1.1 Download</h2><br>
<p>Download the compressed .zip-File from the green "Code"-button.</p><br>
<img src="https://github.com/user-attachments/assets/dc10c4ee-7e7a-4ce4-bddc-c73b0ac5b21b"><br>
<p>Then, move the downloaded .zip-File into the desired directory and click on "Extract all..."</p>
<img src="https://github.com/user-attachments/assets/06749142-ed58-43f0-82a4-3af4d51e673a"><br>
<p>Make sure to remove the last directory since leaving it in will create an additional folder.</p>
<img src="https://github.com/user-attachments/assets/aa8bfca9-371b-4e2a-9396-a6b1625a6ca1"><br>
<h3>1.2 Executing the program</h2>
<p>After navigating into the newly extracted directory, make sure you have at least Python 3.12.6, Pygame 2.6.1 and Visual Studio Code installed. Then, right click the main.py file and click "Open with". From the dropdown menu, select "Visual Studio Code".</p>
<img src="https://github.com/user-attachments/assets/f6cfa59d-9514-4948-9476-8632b33dc3f9"><br>
<p>In Visual Studio Code, click on the run-button in the top right corner.</p>
<img src="https://github.com/user-attachments/assets/d7da5847-007f-420f-aefe-a69691069e3f"><br>
Congratulations, the program ran for the first time!

<h2>2. Settings and Parameters</h1>
<p>On lines 13 to 18, you'll find a section labeled "Parameters". These are settings for the program which you can edit directly in the code. Make sure to only edit the values and only edit them according to the ranges and restrictions given by the variable type.</p>
<h3>2.1 buttonScale</h3>
<p>This is a factor that is applied to the buttons size on field generation. In case your screen cannot display all the buttons without them overflowing over the edge, consider gradually reducing this value.</p>
<h3>2.2 useFullscreen</h3>
<p>By default, the program will start up windowed. This is to make it easier to exit/unfocus the program, as you won't have to go to the main menu to exit or won't have to alt+tab to unfocus.</p>
<h3>2.3 windowResizeFactor</h3>
<p>In case you chose not to enter the program in fullscreen, you can edit the windows size relative to your monitor by tweaking this number. If the buttons are too small, it's recommended to increase this factor, as the buttons size will increase along with the window's size.</p>
<h3>2.4 deltaModeEnabled</h3>
<p>Whether or not surrounding flags should be subtracted from the displayed count on cells("delta mode"). This setting can be changed ingame by either clicking the button in the top right with the Δ-Symbol or by pressing d.</p>

<h2>3. Structure</h2>
<h3>3.1 virtualLocation</h3>
<p>The program recognizes its position in the code by setting the variable "virtualLocation" according to the corresponding virtual location (LOC_MAIN_MENU, LOC_INGAME_UNTIMED, etc.). The main loop will check for this variable and display certain buttons during certain values. The variable is passed around throughout functions and class calls to ensure smooth menu changes during runtime. virtualLocation is always set to -1 (LOC_EXIT) for one frame before actually exiting the game. This is so that the game ends without an error, as exiting pygame and then calling the pg.display.update() function throws an error.</p>
<h3>3.2 Classes</h3>
<p>Each type of button has its own class, which will be displayed and executes its functionality on class call with the __call__ function. The inputs for this class call differ from class to class, it's recommended to use either VSCode's argument displaying functionality or to check the __call__ function of the corresponding class when calling.</p>
<h3>3.3 Vectors</h3>
<p>There's an additional file named vectors.py, in which I defined a Vector class. Since most of pygames position calculation are done with lists that have similar properties to a position vector, it's usually easier to be able to compute vectors directly and then call the "components" attribute when it's required for pygame calculation. The vector class contains basic arithmetic operations between vectors, such as addition, comparision and scalar multiplication.</p>
<h3>3.4 Highscore saving</h3>
<p>Highscores are save in the file "highscores.json". Like that, highscores from different instances of the game can be carried over and will be displayed on program start. This creates an incentive for the user to go faster and push themselves, creating a more interesting environment. Highscores can be manually reset by setting the values for the corresponding mode in the file to -1.</p>
