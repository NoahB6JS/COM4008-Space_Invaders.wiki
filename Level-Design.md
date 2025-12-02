# Level Design

## Requirements:
* Level difficulty increases per level
* array of invaders need to get more challengig, eg. Invader type shows up as levels increase and alien type decrease (easiest).
* Simplified code, not as many lines and not smelly.
* Levels arent finite and keep on going until the user looses all lives.

## Plan:

Use an algorithm instead of a dictionary for each level. 
A dictionary for 10 levels would be very long in comparison to a level algorithm which is infinite and uses less lines of code.

Invader dictionary:
for each invader:
_**"invader": {**_
        _**"img": invader_img,**_
        _**"health": 3,**_
        _**"bullet_type": "hard",**_
        _**"points": 50**_

Create a function which generates the invader layout for the level. 
Invaders chosen from the dictionary and scrambled across the array, the common invaders decreases as level progress and the more challenging ones with more health increase.

## Invader formation:

* As levels increase so does the variation of invaders. Instead of using an extra file or array for the level formation, i've coded an algorithm which * generates the collection of invaders per level so the difficulty increases. 

* The Invader is the hardest type, followed by the squid then the alien. The alien is the most common invader to spawn so the invader array will be mostly made up of them at the start followed by some squid but as the game progresses the chances of an invader will increase.

* Below shows the difference in selection as level += 5:

**Level 1:**
* Mainly aliens and some squid

<img width="491" height="284" alt="Screenshot 2025-12-01 174758" src="https://github.com/user-attachments/assets/2038c509-727d-4a8d-b06d-e33901b1b555" />

**Level 5:**
* Much larger mixture of alien and squid
* 2 new rows of invaders have been added to make it more challenging for the user

<img width="494" height="517" alt="Screenshot 2025-12-01 200350" src="https://github.com/user-attachments/assets/100026e7-3d0c-4f3c-83a4-c8614a6e42d9" />
