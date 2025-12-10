# Level Design

## Requirements:
* Level difficulty increases per level
* array of invaders need to get more challenging, eg. Invader type shows up as levels increase and alien type decrease (easiest).
* Simplified code, not as many lines and not smelly.
* Levels aren't finite and keep on going until the user looses all lives.

## Invader changes by level:
* The invader array will increase in speed as they are shot one by one. Their speed attribute will increase by:  '_0.5 + (level * 0.00005)_'.
* Their y level gets closer to the player making it harder to escape the bullets.


## First plan:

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

## Former invader formation:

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

## New invader formation & Plan:

- The former code had to be change due to the requirments not being reached. Its specifed that the invaders have to be in their rows and as of before they were all randomly placed.

<img width="490" height="333" alt="Screenshot 2025-12-03 165633" src="https://github.com/user-attachments/assets/235c8983-05a9-4bb1-a527-ca6c3c619c7c" />

The new code is only in development but this is it as of 03/12/2025:

_def get_level_config(self): #level calc for invader sequqnce_
        _level = self.level #attribute of game starts at 1_
        _config = {}_
        _config["speed"] = 0.5 + (level * 0.00005)_
        _config["enemy_fire_rate"] = 0.001 + (level * 0.0003)_
        _config["rows"] = min(5 + level // 2, 10)_
        _return config_

- This method is ran at the start of the drawring of invaders funtcion. It gets the stats for each invader attribute using the level variable as a count to the stats to change the difficulty as the game runs. For example, you can see that the amount of rows would increase for every 2 levels.

## Level complete:

- When a level is complete the user is told via the Level complete screen which tells the user what level they have won and with how many points. This adds as a break and gives the program to re-draw the invaders back to their original & resetting the variables like lives.

<img width="672" height="420" alt="Screenshot 2025-12-07 125600" src="https://github.com/user-attachments/assets/b797e1a3-655e-4dca-9f46-96118afb63c8" />

## Additions to the level design:

- The old game version never had a way of viewing any previous scoares on the game. By including a high score saving system using a txt file, you can now see your highest score on the local device. In further versions a feature where the game would show a worldwide leaderboard so everyone can view the highest scores in the game on a server.

- Here is the txt file being created or loaded to store any data if valuable: 
The socre is only saved if higher than the previous score last written into the file.

<img width="1056" height="346" alt="Screenshot 2025-12-09 154701" src="https://github.com/user-attachments/assets/fa750663-17b0-44c7-855c-214c3e9231dd" />

