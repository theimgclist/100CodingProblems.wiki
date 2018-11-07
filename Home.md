**Welcome to the 100CodingProblems wiki!**  

I think this will be my scribble, where I talk about all that happens as I try solving the problems.  
The first problem that I solved which is Fibonacci isn't tough, something which I learnt back when I was in school.  
Yet, it took few hours for me to finish doing the whole thing, which includes coding it in both Java and Python.  
Most part of it was spent on coding the solution in Python since it has been a long time I used Python, I had to go through the syntax and stuff.  
I switched from using Scanner to BufferedReader for taking inputs since I came to know that Scanner is comparatively slower.  
I came to know I can use emulate in Python for having both index and value of list items whereas range can be used when only the indices are required.  

**[[http://www.geeksforgeeks.org/longest-increasing-subsequence/]]**  
The dynamic programming paradigm has two properties: once is **overlapping subproblems**(Fibonacci is an example for this) and the other is **optimal substructure**.  
In optimal substructure problems, the overall solution can be built by constructing/using the solutions of its subproblems.  
In this problem, we will be solving longest increasing subsequence.  
Click the above url for problem description.  
**range()** function in Python:  
* range(0,10) -> iterates from 0 to 9
* range(0,10,2) -> iterates from 0 to 9 with step = 2
* range(10, 0, -1) -> iterates backwards from 10 to 1  

We have old style formatting for print() function in Python:
* %d,%s,%f are format specifiers for integers, strings, floats respectively
* we can add place holders in print method with the above format specifiers
* The variables that contain the actual data can be specified using **%(comma separated variables)**  

Python can return multiple values to the calling function.  
    return 10, "Hello"  

we can use int(), str() to convert int to string and string to int respectively.  

We dont have increment and decrement operators in Python(++,--). +=, -= can be used instead.  
This answer [[https://stackoverflow.com/a/3654936/3464843]] explains why!  

We dont have **||, &&, !** kind of logical operators in python. We should use **or and not** for the same.  
This might have been done for better readability.  

Use len(list) to know the length of the list. Add items to array or list using list.append().  


**[[http://www.geeksforgeeks.org/dynamic-programming-set-4-longest-common-subsequence/]]**  
The video tutorial in geeksforgeeks problem page gives a good intuition on how to solve this problem using tabulation.  
We use **.length** for finding length of character/ numeric arrays.  
For strings, we should use **length()** method.  
**lcs = [[None]*(len2 + 1) for i in range(len1 + 1)]** , here we are creating a 2 dimensional array.  
We have len1 + 1 number of rows, for each of which we have len2 + 1 number of columns.  
    "".join(sequence) -> we have a variable called sequence to which we added characters in each iteration.  
When we print it, we get a list of characters.  
To get it as a string, we use the above join method.  
We have max() function in Python to find the max of several values.  
We used while loop in this problem and used **and** as operator instead of **&&**.  

[[http://www.geeksforgeeks.org/dynamic-programming-set-5-edit-distance/]]  
In Java, Math.min() and Math.max() will take two arguments.  
In Python, max() and min() are not limited to two arguments.  

**Memoization vs Tabulation:**  
[[https://stackoverflow.com/a/6185005]]  
Memoization is a term describing an optimization technique where you cache previously computed results, and return the cached result when the same computation is needed again.  
When you solve a dynamic programming problem using tabulation you solve the problem "bottom up", i.e., by solving all related sub-problems first, typically by filling up an n-dimensional table. Based on the results in the table, the solution to the "top" / original problem is then computed.  
If you use memoization to solve the problem you do it by maintaining a map of already solved sub problems. You do it "top down" in the sense that you solve the "top" problem first (which typically recurses down to solve the sub-problems).  
If all subproblems must be solved at least once, a bottom-up dynamic-programming algorithm usually outperforms a top-down memoized algorithm by a constant factor  
No overhead for recursion and less overhead for maintaining table  
There are some problems for which the regular pattern of table accesses in the dynamic-programming algorithm can be exploited to reduce the time or space requirements even further  
If some subproblems in the subproblem space need not be solved at all, the memoized solution has the advantage of solving only those subproblems that are definitely required  

**1 if a > b else -1** Python's ternary pair operator equivalent. Checks the condition, assign 1 if true, -1 otherwise.  
 
b = Arrays.copyOf(a, a.length);
Arrays.fill(arrayName, value);

for i in range(places): 
   temp = []                                    
   for j in range(places): 
       temp.append(int(input()))
       dist.append(row_list)
  	
matrix = [[]] --> initialize a 2D array  
 
**[[http://www.geeksforgeeks.org/dynamic-programming-set-17-palindrome-partitioning/]]**     
len(str) -> find length of the string  
While initializing boolean values, use the syntax: bool_var = True  
sys.maxsize and -sys.maxsize are Python's equivalents of INTEGER.MAX and INTERGER.MIN  
Instead of waiting until the end of program to compile, do it in stages.  
Once after input, once after functions and once for everything.   
In python you dont need str.charAt() for accessing a particular index. It can be accessed directly using the index like in arrays.  
I declared a variable outside try, inside try block i gave it the size and then initialized it,  
when i tried using it outside try, it was saying it wasnt initialized. maybe it doesnt work done like that?  
I spent hours trying to find why im getting a null pointer exception.  	
All i had to was ask, "Why and when will i get a null pointer exception?"  	
When Im trying to access something that contains null.  
It was clearly showing which line, all I had to do was change isPal[0][i] to isPal[0][i] != null.  
On an other day I would have fixed it in a minute. But today, I'm just not able to focus.  

**[[http://www.geeksforgeeks.org/dynamic-programming-set-18-partition-problem/]]**  
set.append(int(input())) one way to take input of list of items.  
if we are using array indexed way to take input of list, then initialize the array.  
sum(list) -> returns the total of list.   
Start with base cases and terminating cases.  
Start with basic/simple model/approach.  
Once the algorithm is understood, go through wikipedia for more info.  
Even if you solve 1000 programs, there is no use if you dont dry run the code.  
Dont wait until end of program to compile. Do it in stages, once after the code for taking inputs.  
Once after each function definition and once after putting together everything.  

**[[http://www.geeksforgeeks.org/dynamic-programming-set-18-word-wrap/]]**   

``text.split()`` -> split text into words.   
do while in Python:   
``flag = True``
 
```
while flag or condition:   
    flag = False  
    CODE HERE
```  

Java like string builder in Python:  
```
data=""
data += "text here"
```   

**[[https://www.geeksforgeeks.org/dynamic-programming-set-20-maximum-length-chain-of-pairs/]]**   
Different ways to make a dict using two arrays and sorting the dict as per the keys:  

```
keys = ['a','b','c','d'] 
values = [1,2,3,4] 
d = {}
d = dict(zip(keys, values))
d = {key:value for key, value in zip(keys, values)}

for key in sorted(mydict.iterkeys()):
    print "%s: %s" % (key, mydict[key])

keylist = mydict.keys()
keylist.sort()
for key in keylist:
    print "%s: %s" % (key, mydict[key])

import operator
x = {1: 2, 3: 4, 4: 3, 2: 1, 0: 0}
sorted_x = sorted(x.items(), key=operator.itemgetter(0))
```

```
print("Maximum chain that can be formed using the given pairs is %d"%maxlenchain(data,len(data))
```
->method call inside print, it needs % just like variables.   
Coded my first program in Python using a class.    	
It didnt need the condition check:   
```
if __name__=="__main__"
```     
[[https://www.geeksforgeeks.org/dynamic-programming-building-bridges/]]   
[[https://www.pythoncentral.io/how-to-sort-a-list-tuple-or-object-with-sorted-in-python/]]  
-> has good examples explaining how to do sorting in Python for different data structures.	
```
cities = [[6,2],[4,3],[2,6],[1,5]]
cities.sort(key=lambda x: x[0]) #sorting the list of lists based on the 1st element of each list
cities[0][1] # access the 2nd element of the list at index 0, that is 2
```     
[[https://www.geeksforgeeks.org/dynamic-programming-set-21-box-stacking-problem/]]    
[[https://github.com/mission-peace/interview/blob/master/python/dynamic/boxstacking.py]]   
I used the code from above link and used it as it is(I wasnt that lazy to copy paste it though, I typed).   
It used permutations collections of Python, something that I didn't know.   
I learnt few new things through the code, permutations as already mentioned.   
yield which is used along with Python generators.   
Using sort method with a lambda function(this I tried in the before problem for bridge building).   
[[https://www.pythoncentral.io/python-generators-and-yield-keyword/]] -> explains generators and yield with examples.    

[[https://www.geeksforgeeks.org/ugly-numbers/]]      
```
array = [0] * n # another way of initializing an array of n elements   
a = b = c = 0 # declare and initialize more than one variable at once with same value   
```    
[[https://www.geeksforgeeks.org/longest-palindrome-substring-set-1/]]    
```Python
x[2:5] # take a string x, slice it from the index 2 till 5(excluded)   
```  

[[https://www.geeksforgeeks.org/dynamic-programming-set-23-bellman-ford-algorithm/]]   
This problem is coded using a Class in Python.     

[[https://code.google.com/codejam/contest/3264486/dashboard#s=p0&a=0]]   
Method definition should be present before method call.    
```Python  
import fileinput
read = fileinput.input()
testcases = int(read.readline())
for testcase in range(1,testcases+1) :
	S, K = read.readline().split()
# Above piece of code can be used to take input for GCJ.  
print("Case #{}: {}".format(testcase,flips)) # no need to specify %s or % d   
```  

[[https://code.google.com/codejam/contest/3264486/dashboard#s=p1]]   
```Python  
elif(all(x == n[0] for x in n)) # to see if all characters in a string are same  
return int(n)  # if not converted to int, number will be returned with trailing 0s if any  
```  

[[https://twitter.com/python_tip/status/1060083003794182144]]
```
people = ['Jane', 'John', 'Jiri'] 
# Iterate through people 
for p in people: 
    print(p) 
# iterate backwards 
for p in reversed(people): 
    print(p)
reversed(people) == reversed(people) # (Why False? Because reversed returns an iterator,not a list)
```

