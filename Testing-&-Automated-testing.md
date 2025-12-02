# Automated testing



# Testing


## Exception handling:

### Media files test

- When the project loads it firstly checks if all media is installed, by running through an exception where the loop 'tries' to open the image or sound file on by one. It reads the last 3 charcters of the string to see if its png, if its not a png it the else statement runs and assumes its a sound file, _this isn't ideal in the future if we have multiple file formats_. If there is a problem opening said file, the exception prnits out the problem into the terminal and hat file is causing the problem.

Here is the exception handling:

_check_files = ["Media/player.png", "Media/invader.png", "Media/alien.png",_
               _"Media/squid.png", "Media/ufo.png", "Media/bg.png",_
                _"Media/sound/soundtrack.wav","Media/sound/laser.wav"]_

_for file in check_files:_
    _try:_
        _if file[-3:] == "png": #CHecks files extension_
            _file = pygame.image.load(file)_
        _else:_
            _file = pygame.mixer.Sound(file)_
    _except Exception as e:_
        _print(f"ERROR LOADING MEDIA: {file}: {e}") #error message if file not found_
        _pygame.quite()_
        _sys.exit()_


To test this works I removed one of the images from the media file and ran the code
Expecting the code to run the error, which it proceeded to do.

**OUTPUT:** ERROR LOADING MEDIA: Media/sound/soundtrack.wav: Unsupported image format