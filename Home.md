## Unit test plan

### Describe sum

- it should return 8 when adding 4 and 4
- it should return 0 when adding 8 and -8
- it should return 22.3 when adding 11 and 11.3
- it should return -10 when adding 10 and -20

### Describe product

- it should return 0 when multiplying 0 and 2
- it should return 4 when multiplying 2 and 2
- it should return 16.8 when multiplying 4.2 and 4
- it should return -4 when the product of 2 and -2

### Describe min

- it should return 2 when the two numbers are like (2 , 2)
- it should return 1 when the numbers are like (2 , 1)
- it should return -2 when the numbers are like (1 , -2)
- it should return 0.1 when the numbers are like (0.1, 1.1)

### Describe max

- it should return 4 when the numbers are like (4 , 4)
- it should return 5.5 when the two numbers like (4.5, 5.5)
- it should return -1 when the two numbers are like (-1 , -5)
- it should return 8 when the numbers are like (1, 2, 8)

### Describe head(array)

- it should return null if the array is empty []
- it should return 4 if the array is [4, 2, -8]
- it should return 'World' if the array is ['World']
- it should return -2 if the array is [-2, -1 ,5]

### Describe tail(array)

- it should return null if the array is empty []
- it should return 8 if the array is [4, -2, 8]
- it should return 'hello' if the array is ['hello']
- it should return -1 if the array is [7, -2 ,-1]

### Describe mid(array)

- The function should return null if the array is empty []
- The function should return 10 if the array is [5,10,15]
- The function should return ["Nag", "San"] if the array is ["bob", "Nag", "San", "Roy"]

### Describe total(array)

- it should return 0 when the array is empty []
- it should return 10 when the array is [2,5,3]
- it should return -10 when the array is [-2,-5,-3]
- it should return 11.5 when the array is [10, 1.5]

### Describe average(array)

- The function should return null if the array is empty[]
- The function should return 31.25 if the array is [5,15,45,60]
- The function should return -6 if the array is [5,-10,-15]
- The function should return 0 if the array is [5,10,-15]

### Describe smallest(array)

- The function should return null if the array is empty[]
- The function should return 5 if the array [100,5,15]
- The function should return -15 if the array [5,-2,-15]
- The function should return 1.5 if the array [10.5,7,1.5]

### Describe largest(array)

- The function should return null if the array is empty[]
- The function should return 100 if the array is [-5,10,100]
- The function should return -1 if the array is [-1,-100,-500]
- The function should return 1.2 if the array is [1.2, 1.1,0]

### Describe merge(arr1 , arr2)

- it should return null if the arrays are empty arr1[],arr2[]
- it should return [2,-5,8,7] if the arrays are arr1[2,8] and arr2[-5,7]
- it should return [5,7] if the arrays are arr1[] and arr2[5,7]
- it should return [5,0,6] if the arrays are arr1[5,6] and arr2[0]

