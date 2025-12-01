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




