
# Player code documentation:

## Classes:

### Old Game class: 

- The Game class creates the window, sets up the player, enemies, score, level, and all game lists, and prepares everything needed before the game loop starts.

      def __init__(self):

        self.level=1 

        self.score=0 

        self.invaders = [] 

        self.enemy_bullets = [] 

        self.player_bullets = [] 

        self.font = pygame.font.Font(None,32) 

        self.FPS=60 

        self.clock = pygame.time.Clock() 

        self.SCREEN_HEIGHT=500 

        self.SCREEN_WIDTH=500 

        self.screen = pygame.display.set_mode([self.SCREEN_WIDTH, self.SCREEN_HEIGHT]) 

        self.high_score = self.load_high_score() 

        self.player_width=40 

        self.player_height=40 


        self.player = Defender(  

        x=self.SCREEN_WIDTH // 2 - self.player_width // 2, 

        y=self.SCREEN_HEIGHT - self.player_height - 20, 

        img=player_img, 

        l=self.player_width, 

        h=self.player_height, 

        cooldown=20 - self.level //5)

## Updated version of game class: new screen manager class to clean game class up & an invader managment class which holds all invader logic that used to be in the game class.

### Invadermanager class: 
    class InvaderManager:
    def __init__(self, game):
        self.game = game
        self.invaders = game.invaders  # uses same list so nothing breaks

    def draw_invaders(self):#main function for invader blitting and setting up invader array

        self.invaders.clear()
        config = self.game.get_level_config() #gets the level dictionary set as variable 'config'
        rows = config["rows"]

        #starting positions for invader array:
        COLS=8
        START_X=60
        SPACING_X=45
        START_Y=40
        SPACING_Y=35
        max_row=8

        for row in range(min(rows,max_row)): #iterates by row
            for col in range(COLS):

                x = START_X + col * SPACING_X # spaces out each invader by constants
                y = START_Y + row * SPACING_Y #

            # invader type determination based on row and level
                strong_rows = min(1 + self.game.level // 3, 8)
                mid_rows = min(strong_rows + 2, 8)
                weak_rows = min(mid_rows + 2, 8)

                 # row selection for invader type
                if row < strong_rows:
                    inv_type = "invader"
                elif row < mid_rows:
                    inv_type = "squid"
                else:
                    inv_type = "alien"

                types = INVADER_TYPES[inv_type]

                inv = Invader(
                    x, y,
                    types["img"],
                    l=40, h=40,
                    health=types["health"],
                    bullet_speed=types["bullet_speed"] + self.game.level,
                    point_value=types["points"],
                    fire_rate=types["fire_rate"] + (self.game.level * 0.00002)
                )

                inv.speed = 1 + self.game.level * 0.01
                self.invaders.append(inv)

    def move_invaders(self):

        hit_wall = False #while invader hasnt hit the wall

        for inv in self.invaders:
            inv.move()
            self.game.screen.blit(inv.img, (inv.x, inv.y))

            next_x = inv.x + inv.speed * inv.direction # this is the next x position

            if next_x <= 0 or next_x + inv.l >= self.game.SCREEN_WIDTH: # checks if invaders are on either end of screen side
                hit_wall = True

        if hit_wall:
            for inv in self.invaders:
                inv.direction *= -1 # multiplies the direction by -1 to reverse direction
                inv.y += 10 # 10px down if wall is hit

    def invader_shooting_update(self): #invader shooting check

        for inv in self.invaders:
            bullet = inv.shoot()
            if bullet:
                self.game.enemy_bullets.append(bullet)
                invader_shoot_sound.play()

    def check_if_shot_invader(self): #checks if invader has been hit by bullet

        for bullet in self.game.player_bullets:
            for inv in self.invaders:
                if bullet.rect.colliderect(pygame.Rect(inv.x, inv.y, inv.l, inv.h)):

                    if inv.take_damage(): # only if invader health is 0
                        self.game.score += inv.point_value
                        invader_killed.play()
                        self.invaders.remove(inv)

                        for inv in self.invaders:#increase invader speed
                            inv.speed+=0.05

                    if bullet in self.game.player_bullets:
                        self.game.player_bullets.remove(bullet)
                        break

    def check_invaders_reach_player(self):

        for inv in self.invaders:
            if inv.y + inv.h >= self.game.player.y: #if player y reached:
                self.game.screens.end_screen()
                return True
        return False

### ScreenManager class:

    class ScreenManager:
    def __init__(self, game):

        self.game = game
        self.screen = game.screen
        self.high_score = game.high_score

    def start_screen(self):

        font = pygame.font.Font(None,30)
        header = pygame.font.Font(None,50)
        text = header.render("Space Invaders", True, (255,255,255))
        start_text = font.render("Press SPACE to start", True, (255,255,255))
        high_score_text = font.render(f"HIGH SCORE: {self.high_score}", True, (255,255,255))

        running = True
        while running:
            for event in pygame.event.get():
                if event.type == pygame.QUIT: #runs loop until key pressed
                    pygame.quit()
                    sys.exit()
                if event.type == pygame.KEYDOWN and event.key == pygame.K_SPACE:
                    running =False

            self.screen.blit(bg_img, (0,0))
            self.screen.blit(text, (130,100))
            self.screen.blit(start_text, (150,200))
            self.screen.blit(high_score_text, (170,350))
            pygame.display.flip()

    def level_up_screen(self):

        font = pygame.font.Font(None, 48)
        text = font.render(f"Level {self.game.level} Complete!", True, (255,255,255))
        score_text = font.render(f"score: {self.game.score}", True, (255,255,255))
        start_text = font.render("Press SPACE to start level", True, (255,255,255))

        running = True
        while running:           #runs loop until key pressed
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit()
                    sys.exit()
                if event.type == pygame.KEYDOWN and event.key == pygame.K_SPACE:
                    running = False

            self.screen.blit(bg_img, (0, 0))
            self.screen.blit(text, (200,150))
            self.screen.blit(score_text, (180,250))
            self.screen.blit(start_text, (50,350))
            pygame.display.flip()

    def end_screen(self): #onnly called when player looses all lives or invaders reach bottom

        font = pygame.font.Font(None,48)
        text = font.render("Game Over", True, (255, 0,0))
        score_text = font.render(f"Final Score: {self.game.score}", True, (255,255,255))

        if self.game.score > self.game.high_score:
            self.game.high_score = self.game.score
            self.game.save_high_score()

        running= True
        while running:
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    pygame.quit()
                    sys.exit()
            self.screen.blit(bg_img, (0,0))
            self.screen.blit(text, (150,100))
            self.screen.blit(score_text, (130,200))
            pygame.display.flip()

    def pause_menu(self):#small feature added, has no real need but adds to user experience

        font = pygame.font.Font(None, 72)
        small_font = pygame.font.Font(None, 36)

        pygame.event.clear()
        paused = True

        while paused:
            for event in pygame.event.get():
                if event.type == pygame.QUIT: 
                    pygame.quit()
                    sys.exit()

                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_p: #paused state toggled off if P pressed again
                        paused = False

            self.screen.blit(bg_img, (0,0))
            pause_text = font.render("PAUSED", True, (255,255,255))
            info_text = small_font.render("Press P to continue", True, (255,255, 255))
            self.screen.blit(pause_text,  (140,200))
            self.screen.blit(info_text,   (120,300))
            pygame.display.flip( )
            pygame.time.delay(20)

### New game class:

    class Game:
    def __init__(self):

        # all game attributes
        self.level=1
        self.score=0
        self.invaders = [] # main invader lists
        self.enemy_bullets = []
        self.player_bullets = []
        self.font = pygame.font.Font(None,32)
        self.FPS=60
        self.clock = pygame.time.Clock()
        self.SCREEN_HEIGHT=500
        self.SCREEN_WIDTH=500
        self.screen = pygame.display.set_mode([self.SCREEN_WIDTH, self.SCREEN_HEIGHT])
        self.high_score = self.load_high_score()
        self.player_width=40
        self.player_height=40

        # instantiating defender object in game class
        self.player = Defender(
            x=self.SCREEN_WIDTH // 2 - self.player_width // 2,
            y=self.SCREEN_HEIGHT - self.player_height - 20,
            img=player_img,
            l=self.player_width,
            h=self.player_height,
            cooldown=20 - self.level //5
        )

        
        self.screens = ScreenManager(self)
        self.invader_manager = InvaderManager(self)

    
    def save_high_score(self):
        try:
            with open("highscore.txt", "w") as file: #opens file in write mode
                file.write(str(self.high_score))#writes high score to file (only if called & score is higher than previous writing)
        except Exception as e:
            print(f"Error saving high score: {e}") #excpetion handling if file cannot be written to

    def load_high_score(self):

        try:
            with open("highscore.txt", "r") as f: #opens file in read mode
                return int(f.read()) # returns score as intiger to be displayed
        except:
            return 0

    
    def get_level_config(self): # configures invader attributes based on level

        level = self.level
        config = {}
        config["speed"] = 0.5 + (level * 0.00005) #speed increase
        config["enemy_fire_rate"] = 0.001 + (level * 0.0003)
        config["rows"] = min(5 + level // 2, 10)
        return config

    def score_level_display(self, screen):

        #blitting all the score, level and lives text onto the screen
        score_text = self.font.render(f"Score: {self.score}", True, (255,255,255))
        level_text = self.font.render(f"Level: {self.level}", True, (255,255,255))
        lives_text = self.font.render(f"Lives: {self.player.lives}", True, (255,255,255))

        screen.blit(score_text, (10, 10))
        screen.blit(level_text, (self.SCREEN_WIDTH -level_text.get_width() - 10,10))
        screen.blit(lives_text, (self.SCREEN_WIDTH//2 - lives_text.get_width()//2, 10))

    def update_enemy_bullets(self):

        for bullet in self.enemy_bullets[:]:
            bullet.update()
            pygame.draw.rect(self.screen, (0, 255, 0), bullet.rect) # draws enemy bullet in green
            if bullet.y > self.SCREEN_HEIGHT: # removes bullet if wall is hit
                self.enemy_bullets.remove(bullet)

    def update_bullets(self):

        for bullet in self.player_bullets[:]:
            bullet.update()
            pygame.draw.rect(self.screen, (255,255,0), bullet.rect)
            if bullet.y < 0:
                self.player_bullets.remove(bullet)

    def load_next_level(self):# loading next level with all invaders destroyed

        if len(self.invaders) == 0:
            self.level += 1
            self.screens.level_up_screen()
            self.invader_manager.draw_invaders()

    def check_player_hit_by_bullet(self):

        for bullet in self.enemy_bullets:
            if bullet.rect.colliderect(pygame.Rect(self.player.x, self.player.y, self.player.l, self.player.h)):
                self.enemy_bullets.remove(bullet)
                self.player.lives -= 1
                player_loose_life.play()

                if self.player.lives <= 0:
                    self.screens.end_screen()
                    return True

        return False

### Actor class:

- The Actor class represents a game object with a position, size, image, movement speed, direction, and a cooldown timer. It also has a rectangle for collision, and the update() method keeps that rectangle matched to its current position.

class Actor: 

    def __init__(self,x,y,img,l,h,speed,direction,cooldown_counter): 

        self.x = x 

        self.y = y 

        self.img = pygame.transform.scale(img, (l, h)) 

        self.l = l 

        self.h = h 

        self.rect = pygame.Rect(self.x, self.y, self.l, self.h) 

        self.speed = speed 

        self.direction = direction 

        self.cooldown_counter = cooldown_counter  

 

    def update(self): 

        self.rect.topleft = (self.x, self.y)


### Invader class:

- The Invader class is an enemy that moves side to side, can shoot bullets based on a random fire rate, and has health that decreases when hit. It inherits movement and positioning from the Actor class, adds its own stats like health and points and draws itself on the screen.

class Invader(Actor): 

    def __init__(self, x, y, img, l, h, health, bullet_speed, point_value, fire_rate): #invader specific attributes 

 

        super().__init__(x, y, img, l, h, speed=1, direction=1, cooldown_counter=0) # inherited attributes 

        self.point_value = point_value 

        self.health = health 

        self.bullet_speed = bullet_speed 

        self.fire_rate = fire_rate 

 

    def move(self): #move the invader by its direction x the speed 

        self.x += self.speed * self.direction 

        self.update() 

 

    def chance_of_shot(self): 

        if random.random() < self.fire_rate: # shooting mechanism by fire rate 

            return Bullet(self.x + self.l//2 , self.y + self.h, 4, 10, self.bullet_speed, "enemy") #(x,y,l,h,speed,owner) 

        return None 

     

    def take_damage(self): 

        self.health -= 1 #decrease health by 1 

        return self.health <= 0 #returns True to indicated invader death 

     

     

    def draw(self, screen): 

        screen.blit(self.img, (self.x, self.y)) #draws invader on screen - x,y pos 

 

 

    def invader_shooting(self): 

        for inv in self.invaders: 

            bullet = inv.chance_of_shot() #check if invader has been hit by bullet 

            if bullet: 

                self.enemy_bullets.append(bullet) 

                invader_shoot_sound.play() 

                 

    def shoot(self): 

        return self.chance_of_shot()



# Bullet class:

- The Bullet class represents a moving projectile fired by the player or enemies. It stores its position, size, speed, and owner, and its 'update()' method moves it and keeps its collision rectangle aligned.

class Bullet: 

    def __init__(self, x, y, w, h, speed, owner): 

        self.x = x 

        self.y = y 

        self.width = w 

        self.height = h 

        self.speed = speed 

        self.owner = owner 

        self.rect = pygame.Rect(self.x, self.y, w, h) 

 

    def update(self): 

        self.y += self.speed 

        self.rect.topleft = (self.x, self.y) 

 

## Requirement 1 code:

### Player movement:

<img width="417" height="162" alt="Screenshot 2025-12-07 161553" src="https://github.com/user-attachments/assets/32b9cec4-47b3-4b95-afb9-a60234ff2783" />

### Object instantation:

<img width="663" height="460" alt="Screenshot 2025-12-07 161618" src="https://github.com/user-attachments/assets/404c325f-9909-4c9c-a59b-2c31a0b74ccf" />



## Requirement 2 code:

### Code that moves the invaders from side to side:

<img width="969" height="276" alt="Screenshot 2025-12-07 160403" src="https://github.com/user-attachments/assets/5cd680ba-eefe-4e07-bec0-f12cbc6bec50" />
<img width="542" height="75" alt="Screenshot 2025-12-07 160345" src="https://github.com/user-attachments/assets/da3b71ad-038d-4acb-9169-732ae6c6681a" />

### Invader firing bullet randomly:

<img width="383" height="159" alt="Screenshot 2025-12-07 160600" src="https://github.com/user-attachments/assets/2b8e11da-55e1-4757-b66c-4e8f75ef9ba2" />
<img width="788" height="103" alt="Screenshot 2025-12-07 160608" src="https://github.com/user-attachments/assets/74f28adb-830e-4dbd-a83a-819882712d4d" />
<img width="809" height="130" alt="Screenshot 2025-12-07 160547" src="https://github.com/user-attachments/assets/56e2c0a0-f47f-4d30-b797-f65f1bc5a5e5" />

### Speed increase as invader diminished:

<img width="931" height="249" alt="Screenshot 2025-12-07 160817" src="https://github.com/user-attachments/assets/78f018c7-024c-4362-99d9-668b5df93fed" />

### Three types of invaders in dictionary with its attributes:

<img width="821" height="228" alt="Screenshot 2025-12-07 161035" src="https://github.com/user-attachments/assets/ce2846bb-c313-4108-9136-478e7e7dce52" />

<img width="978" height="238" alt="Screenshot 2025-12-06 140732" src="https://github.com/user-attachments/assets/87c1bbcb-0354-4df4-8757-b819a944088d" />


## Requirement 3 code:


## Bullet mechanism:

<img width="477" height="346" alt="image" src="https://github.com/user-attachments/assets/7296d697-7122-4c30-bc9d-080e891e6737" />

## Player firing bullet:

<img width="665" height="56" alt="image" src="https://github.com/user-attachments/assets/b9a8b401-180c-41ae-90de-9f65d37bfc69" />

## Blitting player to screen:

<img width="531" height="110" alt="image" src="https://github.com/user-attachments/assets/5bc4ffe9-6dc8-46ef-8786-33f3439e2a14" />

## Player movement mechanism:

<img width="525" height="78" alt="image" src="https://github.com/user-attachments/assets/85df9a99-4c43-4165-9313-cbcaff6ecf99" />