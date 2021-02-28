# Earth
This class renders the earth, it takes a parameter that specifies the size of the earth. There is also a setting that defines the rotation speed of the earth.

# Meteor
The meteor class does a lot more work, it takes parameters like the earth's size and the players size and calculates with these every frame if it hits one of these objects and changes it state accordingly.
This state can the be accessed from the outside by the controller which determines whether the meteor has to be rendered again or can be removed from memory to avoid memory overflows.

It also calculates the entry point of the meteor into the game. This has to be a circle, in order to be able to give it an angle that it should appear from.

This works by creating an imaginary circle around the visible screen and calculating the polar coordinates with the provided random angle and the radius of the circle. After that the intersection of this trajectory with one of the outside edges of the screen is calculated to find the actual entry coordinates of the meteor.

# Player
The player simply takes an image and its size. The orientation of the player is calculated with the previous and current position of the player to get the feeling that the player image is moving in the direction of the mouse movement.

# Marker
The marker is a representation of the direction meteors came from. It acts like a heat map.

To avoid memory overflows, a new marker checks if there are any surrounding markers that it intersects with. If that is the case the new marker is merged with the existing markers. This means that instead of drawing multiple small overlapping markers each frame, it only has to draw one big marker, therefore being more performant.

# Impact
This model get created when the meteor impacts the earth. It gets created by the MeteorList which also renders its contents every frame.
There is an animation duration for the impact after which it is removed to avoid memory overflows.