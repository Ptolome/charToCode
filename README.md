# charToCode
the repository has two function:
toCode - aloows you to convwer the array of numbers in range from 0 to 300  to compressed string, 
toChar - Functions perform the inverse transformation

There is also a function for analyzing the compression ratio.
REsuls of test in persent:

55.02904310608376   An array of random numbers from 0 to 300 pages with three repetitions
53.76344086021505    An array of 50 random numbers
54.347826086956516   An array of 100 random numbers
54.644808743169406   An array of 500 random numbers
55.23336095001381     An array of 1000 random numbers
95.23809523809523    An array element consisting of one-digit numbers
66.42066420664207   An array element consisting of two-digit numbers
49.93788819875776    An array element consisting of thre-digit numbers

Worst compression performance when using arrays with single-character elements 95.23809523809523%
The best compression ratio is shown by using arrays with three-digit values. 49.93788819875776
