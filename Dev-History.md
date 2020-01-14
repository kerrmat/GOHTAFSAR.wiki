AS 1/13/2020 11:15am

Just added the 'Player.java', 'Weapon.java', and 'Controller.java' classes in the java/classes directory. I also created a main class/file in the java directory. I think I successfully created the 'gohtafsar' package, and I think I successfully called it in main.java, it just doesn't work. Young man is getting a bit spiced on the whole ordeal tbh.

AS 1/13/2020 3:45pm

Fixed the package issue. We now have a buildable main. Added a wiki page for development notes. Currently three objects can be built. Controller.java may be a meme file.

AS 1/13/2020 4:20pm

Removed Controller.java, added Bullet.java. main.java now tests player and weapon objects. Package should be behaving correctly. Currently debating whether or not weapon/bullet classes should have children for various types or if type can be handled as a variable.

AS 1/13/2020 6:20pm

added inline comments for the 3 big object files. added four children to bullet, which is now an abstract class

AS 1/13/2020 7:30pm

created enemy abstract class. created 3 children classes for enemy

### Alpha v1 1/13/2020 7:30pm

AS 1/13/2020 7:40pm

considered deleting matt's compile file because according to dom his mom is "mega gay"

MK 1/13/2020

Added Driver.java file, which contains Graphics rendering, and will ultimately contain the game loop
Added rendering of a rectangle at the player's position