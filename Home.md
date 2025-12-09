
***
#COM4008-Space_Invaders wiki!

# Introduction:

Documentation mark: Documentation and Testing (40%)
For your chosen requirement of your chosen codebase, you are required to document the progress you
make towards the solution. Requirements are designed to have individual components so they can be
worked on and tested independently. However, to present a fully finished working game at the end, you will
also need to connect your code to the code written for the other requirements. So, allow time near the end
of the process for harmonising your solutions to work together.

You should make regular commits to your team GitHub repository, to show progress on writing the code,
as well as testing this. Your team should make use of the ‘wiki’ and ‘issues’ features to document your
progress. For submission purposes you will be required to document which team member was assigned to
each requirement. For this component you will be scored as a team (so you all receive the same mark for
this component, unless there is a compelling reason to award different marks here). For the development
and demonstration components, you will be marked individually on your work.


## Requirements and roles:

### Programming requirements 1:

**Mo:**
The defender (player) should be able to shoot multiple bullets continuously.
Implement collision detection so that invaders are destroyed when successfully shot by the player,
and that the player loses a life and respawns (until run out of lives) when shot by an invader.

### Programming requirements 2:

**Noah:**
The full invaders array should include the three types of aliens. These should move
from side to side, and fire at the player at random. Their speed of movement should increase as the
invaders are reduced in number (from being shot).

### Programming requirements 3:

**Alex:**
The four green barriers should diminish every time they are shot by both the invaders
and the defender/player.


# Method:

The approach we took was to have the backbone of the project as the game assets folder which we have seperate to the other code. This file included all classes besides the game class. Having this approach creates an easier process of refactoring the code, keeping it clean and tidy and beaing able to read the code having all the invader and play attributes in one place, On top of the classes this file has the media files eg. sounds and images, so we know exactly where to add new images and sound to to make edits. Originally the vode was in one file but as you progress to the ending of coding we were able to clean it up and make it lessy "smelly".

In the main.py file we kept the game loop, which would in some sense would control all the code & be the centre to the program. We want to keep this file as clean as possible but being the file where eveyrhting started it still has a lot of unnecessary code which is getting cleaned, simplified and stored in the right place.

# Results:

The game has progressive game play with increased difficulty as the levels progress, adding new, faster shooting & stronger (more health) invaders. The levels are very similar as they go on and very repetative.


# Limitations:

- The file is quite large as the game class is full of methods.
- It doesnt have a UFO feature which was part of the plan.
- No powerups to be colected to make the player have an advantage. should be added in later model.
- Online game leaderboard not available to display, only local computer designed scoring.




