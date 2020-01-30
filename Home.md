Defects found :

1) Possible to create 11 triangles instead of 10 triangles specified in conditions.
* Precondition: 10 triangles are already created.
* Steps to reproduce: Create triangle with sides 3;4;5.
* Expected result: 422 returned: Impossible to create 11th triangle.
* Actual result: 200 returned: triangle created successfully.
* Related Autotest: checkImpossibleToCreateEleventhTriangle.
2) Area of a triangle with 2x Float.MAX_VALUE sides and third side as 1 is equal to 0.
* Precondition: no triangles created prior to the execution.
* Steps to reproduce: Create triangle with 2x Float.MAX_VALUE sides and third side = 1. Calculate area of the triangle.
* Expected result: Actual area value is returned.
* Actual result: Calculated area is equal to 0.
* Related Autotest: maxValueTwoSidesAreaCalculation.
3) Possible to create a triangle which represents a straight line (side1 = side2 + side3) - not exactly a triangle. Might not be bug, need to contact Stakeholders regarding the User Story conditions (such situations must be clarified during requirement testing phase).
* Precondition: no triangles created prior to the execution.
* Steps to reproduce: Create triangle with sides 3;4;7 (side1 = side2 + side3).
* Expected result: 422 returned: Impossible to create non-valid triangle.
* Actual result: 200 returned: triangle created successfully.
* Related Autotest: straightLineTriangleDoesNotCauseException.
4) Possible to input negative values as sides, same situation as specified above , might not be a bug but expected behavior.
* Precondition: no triangles created prior to the execution.
* Steps to reproduce: Create triangle with sides -3;-4;-5 (side1 = side2 + side3).
* Expected result: 422 returned: Impossible to create non-valid triangle.
* Actual result: 200 returned: triangle created successfully. Side values are 3;4;5 correspondingly.
* Related Autotest: negativeSidesLengthsDoNotCauseException.
5) Possible to create triangle with all sides having 0 length. Same situation as specified above , might not be a bug but expected behavior.
* Precondition: no triangles created prior to the execution.
* Steps to reproduce: Create triangle with sides 0;0;0.
* Expected result: 422 returned: Impossible to create non-valid triangle.
* Actual result: 200 returned: triangle created successfully.
* Related Autotest: allSidesZero.
6) Possible to input 4 sides, 4th side ignored. Same situation as specified above , might not be a bug but expected behavior.
* Precondition: no triangles created prior to the execution.
* Steps to reproduce: Create triangle with sides 3;4;5;4.
* Expected result: 422 returned: Impossible to create non-valid triangle.
* Actual result: 200 returned: triangle created successfully. Side values are 3;4;5 correspondingly.
* Related Autotest: fourSides. 
