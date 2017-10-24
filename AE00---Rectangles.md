So if you decided to solve this problem, you are in the right place! I'll try to encourage you to solve the problem 
on your own. I will divide this document into parts of know-how. So you'll approach to this yourself if you will finally 
get the idea! Let's begin.

## Task

Byteman has a collection of N squares with side 1. How many different rectangles can he form using these squares?

Two rectangles are considered different if none of them can be rotated and moved to obtain the second one. During rectangle construction, Byteman can neither deform the squares nor put any squares upon any other ones.

### Input

The first and only line of the standard input contains one integer N (1 <= N <= 10000).

### Output

The first and only line of the standard output should contain a single integer equal to the number of different rectangles that Byteman can form using his squares.
 
## TIP 1
Try to draw the situation. Arrange the rectangles into sequences specified by the side length.

![](https://github.com/Rivenort/Storage/blob/master/AE00_1.png)

## TIP 2 
Specify the length of the sides.

![](https://github.com/Rivenort/Storage/blob/master/AE00_2.png)

Now try to count the rectangles for different N value. Find the pattern.

## TIP 3

Draw the diagonal line across the surface. What have you perceived?

## TIP 4

Now you see that the rectangles below the diagonal line are duplicated. We have to include this fact into the code.
Thus in our algorithm we will move only from left to right and the bottom right corner. 

## CODE

### Facts:
1. In the first line of rectangles we've got always N possible rectangles.
2. We always start going to the right from the square (i x i sides).
3. If the rectangle dimensions are bigger than N then stop checking current line.

`
#include <stdio.h>

int main() {

	int n;
	scanf("%d", &n);

	int result = n;
	int i = 2;
	int j = 2;


	while (i*i <= n) {
		while (i*j <= n) {
			++result;
			++j;
		}
		++i;
		j = i;
	}

	printf("%d", result);

	return 0;
}
`

