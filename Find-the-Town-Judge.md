n a town, there are N people labelled from 1 to N.  There is a rumor that one of these people is secretly the town judge.

If the town judge exists, then:

The town judge trusts nobody.
Everybody (except for the town judge) trusts the town judge.
There is exactly one person that satisfies properties 1 and 2.
You are given trust, an array of pairs trust[i] = [a, b] representing that the person labelled a trusts the person labelled b.

If the town judge exists and can be identified, return the label of the town judge.  Otherwise, return -1.

 

Example 1:

Input: N = 2, trust = [[1,2]]
Output: 2
Example 2:

Input: N = 3, trust = [[1,3],[2,3]]
Output: 3
Example 3:

Input: N = 3, trust = [[1,3],[2,3],[3,1]]
Output: -1
Example 4:

Input: N = 3, trust = [[1,2],[2,3]]
Output: -1
Example 5:

Input: N = 4, trust = [[1,3],[1,4],[2,3],[2,4],[4,3]]
Output: 3
 

Note:

1 <= N <= 1000
trust.length <= 10000
trust[i] are all different
trust[i][0] != trust[i][1]
1 <= trust[i][0], trust[i][1] <= N


## solution:

we just need to maintain 2 arrays:
 1. Those who trust the people - 
 2. The person who are trusted

so make the array length to same as the number of people and fill with 0
now start loop and fetch the array value
to keep the indexes correct just reduce the numbers by 1
now increase those indexes of two new array we created with reduced number
so now we exactly know how many people are trusted and how many people trust other

so now we just have to check that person from 1st list who does not trust any one ie. the value must be 0
and in the 2nd array we need to find that value which is 1 less than number of people

else return -1


