Defects found (short list, detailed):

1) Possible to create 11 triangles instead of 10 triangles specified in task.
2) Possible to create a triangle which represents a straight line (side1 = side2 + side3) - not exactly a triangle. Might not be bug, need to contact Stakeholders regarding the User Story conditions (such situations must be clarified during requirement testing phase).
3) Possible to input negative values as sides, same situation as in 2) , might not be a bug but expected behavior.
4) Possible to create triangle with all sides having 0 length. (Could be acceptable behavior)
5) Possible to input 4 sides, 4th side ignored. (Could be acceptable behavior)
6) Area of a triangle with 2x Float.MAX_VALUE sides and third side as 1 is equal to 0
