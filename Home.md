Arrays SDE sheet questions Notes:
1. **Set Matrix Zeroes**
->(Brute force: Ask what numbers can the matrix contain, say positive numbers. Traverse the matrix for each zero, travers that row and column and set all to -1 if the number is not 0. Then traverse the matrix again for each -1 set it to 0. Complexity: O((n*m)*(n+m))).
->(Better approach: Take two single dimensional dummy boolean arrays for row and column. For each zero set the corresponding value of dummy matrix to true. Traverse the matrix again, if the row or col value is true for any i&j set that matrix[i][j]=0****
Complexity: Time: O(n*m + n*m) Space: O(n)+O(m))
<img width="340" alt="image" src="https://user-images.githubusercontent.com/77200627/179410738-6b6e3ec2-e56d-41db-aa54-8ecd487400d2.png">

->**Optimal Approach**: Useing the first row and column of the matrix as the dummy dummy arrays. For every 0 we set the corresponding value of 0th row and column as 0. Trick here is to use a variable for column 0,(col0). If any of the value of 0th col is 0 then instead we set the col0=false. Instead if we modified the value to 0 then while checking for 0th row we will misinterpret this 0 as original 0 and end up modifying the entire row. Since we are handling the 0th column, the j loop will start form 1. Second trick is while traversing the array for second time where we modify the values, we will traverse backwards. This is required as we have to check 0th row and col for each [i][j], if we start from top the dummys will be modified and first and subsequently all the rows and columns will be affected. 
_Complexity: Time: O(n*m + n*m) Space: O(1)_.
<img width="340" alt="image" src="https://user-images.githubusercontent.com/77200627/179411416-50d02321-e7b3-4162-8eba-ca68f6901e12.png">
***

