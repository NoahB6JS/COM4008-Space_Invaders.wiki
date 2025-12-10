# Automated testing



# Testing

## Pytest:

### **1)**
The first test was using the pytest package. I wanted to use it by inserting data into attributes and see how the code would deal with it.

The function 'TestInvader' tests the code to see if the invader will get removed after loosing 3 lives, it does this by asserting one less life each time and does a check each time to see if it allows it.

**This tests that the 'take_damage' method makes the invader health decrease properly and when the invaders health is == 0, it only ouputs True - confirming the enemy mechanics work properly.**

<img width="926" height="363" alt="Screenshot 2025-12-07 172523" src="https://github.com/user-attachments/assets/df4b2db5-7526-4aea-af83-4dce67f7561c" />

**OUTPUT:**

- By running this code in the terminal the test was able to carry out the one specific test method in my testing file:_python -m pytest test_game.py::TestInvader::test_take_damage___

<img width="1422" height="139" alt="Screenshot 2025-12-07 172620" src="https://github.com/user-attachments/assets/a10c72e6-71be-4d48-9a01-42fcb541e06c" />

**This suggests the test ran and passed succefully without any crashes, confirming the taking damage mechanism works perfectly.**

### 2)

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


# Functional testing:

# edge case testing:


