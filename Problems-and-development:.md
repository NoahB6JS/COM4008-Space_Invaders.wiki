# Problems and development:

The invader spacing is off and look crammed together.
It doesn't match with the original game.
To fix, I need to increase the invader.x spacing to create a larger gap.

**Originally:**

<img width="433" height="374" alt="Invader spacing problem" src="https://github.com/user-attachments/assets/6774bc99-6d7b-49a3-b3b1-e06b3d258e3c" />

**After:**

<img width="488" height="333" alt="Screenshot 2025-11-26 at 12 19 26" src="https://github.com/user-attachments/assets/7d15c7a1-f78d-438b-ba44-3b81d0d1bdaf" />

## Invader bullet problem:
- As you can see in the image the bullets are getting blitted instantly as the invader moves and they arent moving far as the speed for the bullets were very low. This issue erose because I was appending the individual invader bullet types to the invaders bu the variables were wrong.

<img width="499" height="528" alt="Screenshot 2025-11-30 120527" src="https://github.com/user-attachments/assets/1be10bcb-36fa-47b1-ba17-0446c47c6965" />

## Level progression problem

- As levels surpase the 5th level the invaders misberhave and fall right of the screen. 

Here you can see what happened 2 seconds into running the game:

<img width="495" height="489" alt="Screenshot 2025-12-01 201838" src="https://github.com/user-attachments/assets/e2021830-0e1f-49da-87a1-a9c421f45f1f" />

##Invader sequnce problem:

- Hvaing not read the requirments properly
