# Automated testing



# Testing

## Pytest:

### **1)** Testing take damage mechanism
The first test was using the pytest package. I wanted to use it by inserting data into attributes and see how the code would deal with it.

The function 'TestInvader' tests the code to see if the invader will get removed after loosing 3 lives, it does this by asserting one less life each time and does a check each time to see if it allows it.

**This tests that the 'take_damage' method makes the invader health decrease properly and when the invaders health is == 0, it only ouputs True - confirming the enemy mechanics work properly.**

<img width="926" height="363" alt="Screenshot 2025-12-07 172523" src="https://github.com/user-attachments/assets/df4b2db5-7526-4aea-af83-4dce67f7561c" />

**OUTPUT:**

- By running this code in the terminal the test was able to carry out the one specific test method in my testing file:_python -m pytest test_game.py::TestInvader::test_take_damage___

<img width="1422" height="139" alt="Screenshot 2025-12-07 172620" src="https://github.com/user-attachments/assets/a10c72e6-71be-4d48-9a01-42fcb541e06c" />

**This suggests the test ran and passed succefully without any crashes, confirming the taking damage mechanism works perfectly.**

### 2) Health decrease test

The second test was to test if the player takes damage correctly when the health is manualy inserted:

<img width="564" height="203" alt="Screenshot 2025-12-07 182459" src="https://github.com/user-attachments/assets/3d27ab4f-e7aa-4171-8f20-ece08e6b0e46" />


**OUTPUT:**

<img width="1415" height="139" alt="Screenshot 2025-12-07 182510" src="https://github.com/user-attachments/assets/0a735bc5-69ef-428b-b322-5c163963c49a" />

**This suggests the test ran and passed successfully without any crashes because it says 1 passed in all green suggesting the one test is correct, confirming the taking damage mechanism works perfectly.**

## Exception
 handling:

### Media files test

- When the project loads it firstly checks if all media is installed, by running through an exception where the loop 'tries' to open the image or sound file on by one. It reads the last 3 charcters of the string to see if its png, if its not a png it the else statement runs and assumes its a sound file, _this isn't ideal in the future if we have multiple file formats_. If there is a problem opening said file, the exception prnits out the problem into the terminal and hat file is causing the problem.

Here is the exception handling:

<img width="575" height="314" alt="Screenshot 2025-12-07 163044" src="https://github.com/user-attachments/assets/429b8baa-fcb7-4684-b265-c1ee106b5d82" />

To test this works I removed one of the images from the media file and ran the code
Expecting the code to run the error, which it proceeded to do.

**OUTPUT:** ERROR LOADING MEDIA: Media/sound/soundtrack.wav: Unsupported image format

### Game loop error handling:

<img width="344" height="510" alt="Screenshot 2025-12-07 163711" src="https://github.com/user-attachments/assets/757576c8-126f-482b-8ea6-980253abf905" />

- Exception handling checks if eveything in the main game loop works as it should.
- Only problem is as its a large bunch of code it wont say which method istelf that doesnt work.


# Bug list:

## Image & Sound not loading:

**Problem:** The file names used for the images and sound were different to the names being used to call them in the code, meaning i'd get an error every time I ran the code.

**Solution:** Changing all the media names to match their variable names.

## Incorrect indentation:

**Problem:** Having incorrect indentation on multiple occasions in loops and conditional statements outputting an indentation error.

**Solution:** Using the tab button to move the code forward or moving the code back into its needed spacing.

## Wrong path errors for invader:

**Problem:** Media being loaded in using the wrong file type (jpg, png, wav) which the code didn't recognise in the name.

**Solution:** Changing the original file type or the medias reference location in the code.

## Infinite invader movement problem:

**Problem:** I had written the invader movement twice making a duplication error. The code looked like this: _for inv in game.invaders:_
    _inv.update()_

_for inv in game.invaders:_
    _inv.x += inv.speed * inv.direction_

- This meant that the movement and update logic happens twice per frame.

**Solution:** I cut the code down and removed the multiple update methods.

## Player not taking damage from invader bullets:

**Problem:** The invaders would shoot their bullets and the enemy bullets would collide with the players boundary coordinates but not demolish the bullet or take damage to the player. The problem was the bullets were not being appended to the enemy bullets list at the same time as the  code for bullet detection and life deduction wasn't in place correctly.

- for bullet in enemy_bullets:
    if bullet.rect.colliderect(player.rect):
        player.health -= 1

This code never ran as the bullets shot weren't being detected.

**Solution:** To append the bullets to the list this simple code was needed.

- _enemy_bullets.append(EnemyBullet(x, y))_

### Broken invader speed:

**Problem:** By the time the user reached any level after 5 the invaders speed would be x10 the speed it should and would bounce between the walls and off the screen in a matter of seconds. I was updating the speed on multiple occasions, firstly and correctly in the invader attributes selection like this: _0.5 + (level * 0.00005)_, but another 3 times after that but in this form: for inv in _game.invaders:_
    _inv.x += inv.speed * inv.direction_
    _inv.update()_.

This made the speed have a massive speed spike at level 6 from 5.

**Solution:** Only write the speed variables increase by level once in the program, doing so fixed the entire code and now works perfectly fine.


# Functional testing:

# edge case testing:


