Day 04(07/08/2026)


Rotten Oranges | Assignment


Question is to find the minimum minute required for all oranges to be rotten.


2 represents rotten orange
1 represents fresh orange
0 represents empty space.


Every fresh orange that is adjacent(left, right, up and down) to rotten orange gets affected.


If all the oranges are not rotten, return -1.


Example 1:


Input:
3 3
2 1 1
1 1 0
0 1 1


Output:
4


Explanation:


Oth minute            1st minute         2nd minute              3rd minute           4th minute
                         


2 -- 1 1               2  2 -- 1         2  2  2                 2  2  2                2  2  2
|                      2--1    0         2  2  0                 2  2  0                2  2  0
1    1 0               0  1    1            |                    0  2--1                0  2  2
0    1 1                                 0  1   1


Example 2:


Input:
3 3
2 1 1
0 1 1
1 0 1


Output:
-1




This question uses BFS (Breadth First Search) to find the minimum minute.


First, we'll traverse through all the elements to find the rotten orange. Create a queue,


When we look at first example,


In 0th minute the queue will be [(0,0)]
In 1st minute the queue will be [(0,1) (1,0)]
In 2nd minute the queue will be [(0,2) (1,1)]
In 3rd minute the queue will be [(2,1)]
In 4th minute the queue will be [(2,2)]


BFS is the best choice because the rot spreads level by level. In every minute, a rotten orange affects its 4-directionally adjacent fresh oranges. Each BFS level represents one minute, which helps us find the minimum time required for all oranges to rot.


Why not DFS?


DFS is not the best choice because DFS explores one path deeply before exploring other paths. This does not match the way the rot spreads, because all adjacent oranges are affected simultaneously.


