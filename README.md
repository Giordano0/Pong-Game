📂 Project Structure

The game is divided into four main Python files to maintain a clean and modular codebase:



1\. main.py

This is the entry point of the application. It orchestrates the game by:



Initializing the Screen: Sets up the 800x600 black window and turns off animations using tracer(0) for smoother manual updates.



Managing the Game Loop: A while loop runs the game logic, calling screen.update() and ball.move() repeatedly.



Collision Detection: Checks if the ball hits the top/bottom walls or the paddles.



Score Management: Detects when a paddle misses the ball and tells the scoreboard to update.



2\. paddle.py

Defines the Paddle class, which inherits from Turtle.



Customization: Reshapes the default square into a vertical rectangle using shapesize(stretch\_wid=5, stretch\_len=1).



Movement: Contains the go\_up() and go\_down() methods to shift the y-coordinates by 20 pixels.



3\. ball.py

Defines the Ball class, which manages the physics of the game.



Movement Vectors: Uses x\_move and y\_move attributes to determine direction.



Bouncing Logic: The bounce\_y() and bounce\_x() methods reverse the movement direction when a collision is detected.



Speed Scaling: Includes a move\_speed attribute designed to make the game faster as it progresses.



4\. scoreboard.py

Defines the Scoreboard class for UI management.



State Tracking: Keeps track of l\_score and r\_score.



Dynamic Rendering: Clears and rewrites the score on the screen whenever a point is awarded using the .write() method.



🛠️ How It's Built

The Coordinate System

The game uses a standard Cartesian coordinate system where (0,0) is the center of the screen.



Walls: Collisions are triggered when the ball's y-coordinate exceeds 280 or falls below -280.



Paddles: Collisions are calculated using the .distance() method. If the ball is within 50 pixels of a paddle and past a certain x-threshold (320 or -320), it reverses direction.



Event Listening

The game uses screen.listen() to capture keyboard inputs:



Right Paddle: Controlled with the Up and Down arrow keys.



Left Paddle: Controlled with the "w" and "s" keys.



Smooth Animation

By using screen.tracer(0), the game avoids the "stutter" of the turtle drawing every movement. Instead, all movements are calculated "behind the scenes," and the screen only refreshes once per loop iteration via screen.update().

