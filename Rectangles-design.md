# Introduction
On this page, I will board the design "Rectangles" challenge for my technical interview 

for the challenge we will need to cover 3 main functionalities:

1. Intersection
2. Containment
3. Adjacency

and the implementation of an entity that represents the rectangles 

# Rectangle entity
## Definition
A rectangle is a polygon with four sides where all angles are equal to 90 degrees 

![Rectangle1 drawio](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/a55292db-c4bf-4ecc-92c3-2f971fa4c2d0)

taking this into account we can notice that for drawing a rectangle we only need two points whose angles are opposite, those angles could be (using the image above as a reference) A and D or B and C. because, with the information of two points, we can infer the height and width of the whole rectangle

for drawing the rectangle we are going to use a cartesian plane, since there's no constrain for this we will use only the first quadrant

![planocartesiano drawio](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/f7075b28-7111-42f8-bd41-b501f3414768)

with the definitions we mentioned above, it is essential to note that for the rectangle to be able to "exist" it is vital that the size in width and height needs to be greater than 0 

![rectangleinfirstqudrant drawio](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/886bbba4-45a4-4453-9ad1-28dd41c5652a)

## Entity

![RectangleEntity drawio](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/1539b326-0793-4646-8ac0-73c36fcec14d)

for the entity, A, B, C, and D points were added as properties following the convention of the first image above on the definition, each is a Point class and contains the coordinates of the corners

Height and width were added to have easy accessibility to the values 

the constructor has a particularity and is that only accepts two points and with the help of the other two auxiliary functions "calculateCBpoints" and "calculateHeigthWidth" will construct the whole object 

Getters and Setters weren't added on the diagram, the class will have getters for all properties but no setters since set is not needed for initial implementation

# Rectangle Operator
## Definition
this is an abstract class that has 3 public functions, one for each operation:

1. itsIntersection
2. itsContainment
3. itsAdjacency

## itsIntersection