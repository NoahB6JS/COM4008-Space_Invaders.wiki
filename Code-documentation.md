
# Player code documentation:

## Classes:

### Game class: 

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