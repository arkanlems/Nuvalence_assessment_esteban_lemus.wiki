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

here are the cases of the intersection or not an intersection

### Case 1: No intersection

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/696928fb-42ec-4646-8b35-bc18f5d22a32)
![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/049c406f-53ed-4caf-a169-741c5f9a3ad9)

none of the sides of both rectangles are crossed

### Case 2: Complete intersection

one rectangle split the other rectangle 

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/6cddcd57-4037-445c-9b1f-960ed35db0cb)
![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/276a66fd-633a-40de-9f45-9b7ac1c3f857)

### Case 3: Partial intersection

two sides of one rectangle cross one side of the other rectangle

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/02f6fe20-1ff4-4f30-9cca-ecf7eb0d62d1)
![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/f4026a7f-b0d9-45fe-b5c5-1c3a21636a88)

### Case 4: Height width intersection

one height side cross with one with side and reverse

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/b62ef757-7519-46d3-92ef-c64e343f6272)
![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/03d24976-51d9-4fda-96ee-061c19e15649)

for the intersection functionality, we will support the number of intersections between the sides of each rectangle

## Containment
here is the definition and the approach to contentment and non-containment 

### Case 1: Containment

full containment of one rectangle inside another

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/dee0b142-70a1-45de-b1d0-fe3de799714d)

### Case 2: No Containment

no containment or intersection (no containment)

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/d48a848c-b9f5-4b69-b843-7e5ea0fd6a31)
![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/53e42d9f-3182-4a55-8b44-33fec5478a16)

## Adjencency

this functionality will tell us if the rectangles are adjacent 

### Case 1: Sub-line

one of each side of the rectangle is adjacent but one of the sides is shorter and is between the size of the other rectangle

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/9d282084-5bac-41fa-8c15-68fdb7ea7014)

 
### Case 2: Proper

one of each side of the rectangle is adjacent and are exact same size on that side

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/d3972ebb-65ab-475c-b682-07422be2d1bc)


### Case 3: Partial

one of each side of the rectangle is adjacent but the sides don't share the whole surface 

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/a7eb75e6-c88b-43f7-ac17-2cbf2a0b96e9)


### Case 4: Nonadjencent

there are no sides adjacent 

![image](https://github.com/arkanlems/Nuvalence_assessment_esteban_lemus/assets/26074775/6b5f202d-cd18-461d-9f77-7d3dc4556ea0)








