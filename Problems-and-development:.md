# Problems and development:

# Class reformation: 

- The game class was full of way too many methods liek the creens and invader/player functions so by splitting it into multiple new ones it would make the code much smoother and less smelly.



# Level progression problem

- As levels surpase the 5th level the invaders misberhave and fall right of the screen. 

Here you can see what happened 2 seconds into running the game:

<img width="495" height="489" alt="Screenshot 2025-12-01 201838" src="https://github.com/user-attachments/assets/e2021830-0e1f-49da-87a1-a9c421f45f1f" />

# Invader sequence problem:

- Having not read the requirements properly, the invaders have ho be in there equal lines, where by invaders where ranodmly formated but equal to the levels difficulty. I changed this by writing them at just a row of invader and each row increases in difficulty of invader as you go through the levels. By level 3 the top row should have the hard invader slowly coming in has each level goes on.

- Here you can see that on level 1 it looks more similar to the original game with rows filled with the same invader:

<img width="495" height="385" alt="Screenshot 2025-12-02 171854" src="https://github.com/user-attachments/assets/813a186e-ea10-4da4-a6de-70d00b13bd9d" />

**The code for this is: **

                _if self.level >= 3:_
                    _if row < 1:_
                        _inv_type = "invader"  _
                _elif row < 3:_
                    _inv_type = "squid"_
                _else:_
                  _inv_type = "alien"_
                
                _types = INVADER_TYPES[inv_type]_
            
                _inv = Invader(_
                    _x, y,_
                    _types["img"],_
                    _l=40, h=40,_
                    _health=types["health"],_
                    _bullet_speed=types["bullet_speed"],_
                    _point_value=types["points"],_
                    _fire_rate=types["fire_rate"]_
            _)_
            
                inv.speed = 1 + self.level * 0.01  
                self.invaders.append(inv)

**This is what it was before:**

            _for r in range(ROWS):_
               _for c in range(COLS):_
                
                _x = START_X + c * SPACING_X_
                _y = START_Y + r * SPACING_Y_
                _inv_type = pick_invader_type(self.level)_
                _types = INVADER_TYPES[inv_type]_
                _inv = Invader(x,y,types["img"],40, 40,types["health"],types["bullet_speed"],types["points"],types["fire_rate"])_
                _inv.speed = config["speed"]_
                _self.invaders.append(inv)_

- The difference is how the levels were planned out. Now they are structured more realistic because its just plotted row by row inserting a certain incader depending on the amount of rows and the postion in the row loop.
- Before, the code was instantiating the invader object by passing in the types of invader it had selected through the 'choose invader function' which chose an invader depending on its probability of it being chosen but now they're chosen by row and level - this cut down the code by removing an entire function.



The invader spacing is off and look crammed together.
It doesn't match with the original game.
To fix, I need to increase the invader.x spacing to create a larger gap.

**Originally:**

<img width="433" height="374" alt="Invader spacing problem" src="https://github.com/user-attachments/assets/6774bc99-6d7b-49a3-b3b1-e06b3d258e3c" />

**After:**

<img width="488" height="333" alt="Screenshot 2025-11-26 at 12 19 26" src="https://github.com/user-attachments/assets/7d15c7a1-f78d-438b-ba44-3b81d0d1bdaf" />

# Invader bullet problem:
- As you can see in the image the bullets are getting blitted instantly as the invader moves and they arent moving far as the speed for the bullets were very low. This issue erose because I was appending the individual invader bullet types to the invaders bu the variables were wrong.

<img width="499" height="528" alt="Screenshot 2025-11-30 120527" src="https://github.com/user-attachments/assets/1be10bcb-36fa-47b1-ba17-0446c47c6965" />


# Newly added features:

## Pause screen:

- I added a feature so the code now pauses when the 'P' key is pressed.

## High score:

- Now so the user can see their highest score before they play the game and is saved in a file on their local device.
- A file is created if not already existing to be written over only if the score is bigger than the stored number in the file.
- The highest score is blited on to the start screen before they play.





