AS 1/13/2020

Just added the 'Player.java', 'Weapon.java', and 'Controller.java' classes in the java/classes directory. I also created a main class/file in the java directory. I think I successfully created the 'gohtafsar' package, and I think I successfully called it in main.java, it just doesn't work. Young man is getting a bit spiced on the whole ordeal tbh.

AS 1/13/2020

Fixed the package issue. We now have a buildable main. Added a wiki page for development notes. Currently three objects can be built. Controller.java may be a meme file.

AS 1/13/2020

Removed Controller.java, added Bullet.java. main.java now tests player and weapon objects. Package should be behaving correctly. Currently debating whether or not weapon/bullet classes should have children for various types or if type can be handled as a variable.

AS 1/13/2020

added inline comments for the 3 big object files. added four children to bullet, which is now an abstract class

AS 1/13/2020

created enemy abstract class. created 3 children classes for enemy

### Alpha v1 1/13/2020

AS 1/13/2020

considered deleting matt's compile file because according to dom his mom is "mega gay"

MK 1/13/2020

Added Driver.java file, which contains Graphics rendering, and will ultimately contain the game loop
Added rendering of a rectangle at the player's position

AS 1/13/2020

removed time stamps from wiki, not necessary or accurate tbh. added another enemy class. sipping a few beers while contemplating what to f around with next.

AS 1/21/2020

modified several class files to better reflect new design. some objects have width and height to reflect their eventual object size (will work towards all objects). fire rate is now handled by each specific weapon. cooldown timer on each weapon will also be handled by each weapon object. updated a slew of values. completely UNTESTED