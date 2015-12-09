1. Tankybanky. Shoot-em-up arcade shooter with tanks 4-8 players. (Think 80-s arcade)

2. Each user is represented as a tank. Every tank has a different colour. Sounds from firing the cannon and a simple chat interface. Projectiles are colored as the player (also chat)

3. Parabollic trajectory for projectiles. Dynamic lighting depending on the light-source.

4. 4-8 players (at minimum).  The basic design is solving this through a server-client relationship. Clients themselves check collision. Server checks for hits on other players.

5. Moving around the environment, shooting projectiles at eachother. also shooting projectiles which hits walls. Other functionality is chatting between players.

6. Automatic turrets (which rotate and check if someone is within its range and tries to shoot that tank)

7. 
 a) Minimum data sent (package aggregation?)

 b) Heterogeneity is achieved by allowing players to play on either windows or linux.. Maybe in-browser client also?

 c) Clients calculate collisions. Server validates hits.

 d) Collision detection (Quadtree based mapping to know if collisions occur faster)

 e) Consensus algorithm to check who should take-over server if server goes down.

 f) Reduce communication (more calculations on clients.) 

 g) Configuration: Configfiles (global settings and personal settings).
 Deployment: installer.

8. Working process in this process will be similar fashion as the kanban-method. We will try to plan up the work into smaller issues and then keep regular meetings and setup deadlines.

9. Sounds from other tanks (both motor and shooting sounds) from both friendly and enemy.

### TODO/DISCUSS:
* Minimap
* Gamerules (What happens during hits)?