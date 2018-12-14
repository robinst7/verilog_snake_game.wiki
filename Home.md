Welcome to our Verilog Snake Game Wiki!

By: Timothy Robinson and Ruoyu Xu 

[Here is a link to a video of our game being played!](https://youtu.be/d792YDVcSM0)

**Problem:**
We needed to build a snake game that is playable on an FPGA. The rules of the game are simple in theory and not very different from the normal game snake. Here are the rules that that game follows:
* The snake spawns in the same spot every time.
* If the snake runs into itself, or hits the outside border, the game ends.
* The body of the snake will follow the same path as its head. 
* If you try to go in the opposite of your current direction, you will not be allowed. 
* The food is randomly spawned within the game's playable region.
* If the snake eats the food, its size grows. 

**Required Components:**
In order to play this game you will need Quartus. Quartus is the program we used to compile our code, and program our FPGA board. You will also need an FPGA. For best implementation you should use the same one we used. Our game runs on an Altera DE2-115 board. You will also need a PS2 keyboard to control the snake, and a monitor with a VGA port to see the game. 


**Simple Description:**
We began our design with code from someone making a similar project[1]. Our first step was trying to get their project to function properly on our own hardware. This required some changes to pin assignments, but was otherwise rather simply done. One of the more difficult parts done using this code was the VGA controller. This module did the job of displaying our game to the VGA screen. Our next step was changing how the game looked. The code that we began with had the game mostly in different shades of blue. We wanted to go for a classic snake game with a black background, green snake, and red food (apple). This required us to make some changes to their code with multiple trial and errors. 

Next, we wanted to change how the snake looked. Our first step here was making the snake smaller so that it looked more like a snake and less like a collection of large blocks moving about the screen. This was met with some issues because once the snake was smaller, it did not agree with the game's clocking, and every time we would eat an apple the snake would grow into itself and the game would think their was a lethal collision. We fixed this by also making the snake move slower so that it matched its growth when it would eat. 

Our next change was to the collision properties of the snake. The initial setup had a collision property that we believed disagreed with our design. If the player were to try to change the snake direction to one opposite of its current direction of travel, it would result in an instant fatal collision. Instead, we changed the code so that the game would simply not allow you to change your direction in such a way. 

Finally, we wanted to change the input for the game. This required the most effort to get functioning properly. The game was originally controlled by the push-buttons on the FPGA. We wanted the snake to be controlled by the keys (WASD) on a PS2 keyboard. This required us to take in the data from the keyboard and find the bits of code that identified the key being pressed and tell it to change the direction of the snake. 

**Code Explanations:**

![](https://i.imgur.com/uQoc1Xw.png)

kbInput(): This module is what we used to take in the data from our keyboard and output a direction in the form of a 5-bit number to our snake body module. 



![](https://i.imgur.com/ZvKECyW.png)

clks_Generator() : This module was used to generate the different  clocks that we would need to run our snake game. 



![](https://i.imgur.com/sHSxHAc.png)

VGA_Controller() : This module functioned as the driver that allowed us to output our game to the VGA screen. 



![](https://i.imgur.com/f6u3Xbz.png)

random_apple() : This module is how we calculated where we would place a random apple at the start of the game and whenever a new one needed to be spawned. 



**How to Play:**
Once the game has been programmed to your FPGA, flip SW17 to on. This enables the game to begin. Once you do this the snake is waiting for your input from the keyboard to start moving. Press W to go up, A to go left, S to go down, and D to go right. After a failure from hitting the boarder or the snake itself, just toggle the switch and the snake will start moving again. If you manage to eat 18 apples, the game will automatically reset. Enjoy!

**Possible Improvements:**
We would have liked it possible to actually win the game and fill the screen with snake, but our current design only allows it to grow to a certain length (36) before it restarts. We would also like it if when you reach 36 instead of starting over, we show some sort of "YOU WIN" screen. Another possible improvement would be adding "GAME OVER" to the red screen that shows when the snake dies. 

**Conclusion:**
This project ended up being rather difficult, despite the large amount of help we got from past implementations of the design. The hardest part was getting the keyboard to work, especially because the game was originally meant to be played using the push-buttons. With our simple understanding of how Verilog works we were able to look at code and tell what it does, sometimes with a little experimentation, and make changes to it to change its functionality. 

**Sources:**
[1] https://github.com/mohamedAlmorsi/snake-game-FPGA-Verilog
[2] https://www.instructables.com/id/Snake-on-an-FPGA-Verilog/