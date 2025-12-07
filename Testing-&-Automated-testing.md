# Automated testing



# Testing

## Pytest:

The first test was using the pytest package. I wanted to use it by inserting data into attributes and see how the code would deal with it.

The function 'TestInvader' tests the code to see if the invader will get removed after loosing 3 lives, it does this by asserting one less life each time and does a check each time to see if it allows it.

**This tests that the 'take_damage' method makes the invader health decrease properly and when the invaders health is == 0, it only ouputs True - confirming the enemy mechanics work properly.**

<img width="947" height="298" alt="Screenshot 2025-12-07 170626" src="https://github.com/user-attachments/assets/98021379-0459-4a2c-976a-13660d42edc3" />

## Exception handling:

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

