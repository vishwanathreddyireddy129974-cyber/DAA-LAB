PRACTICAL 1:

Summary :

This practical was used to implement and analyze five sorting algorithms: Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, and Quick Sort. Each algorithm sorts the elements in ascending order, but their working methods and execution times are different.

Bubble Sort repeatedly compares and swaps adjacent elements.(Best Case: O(n)Average Case: O(n²)Worst Case: O(n²))

Selection Sort finds the smallest element and places it in the correct position.(Best Case: O(n²)Average Case: O(n²)Worst Case: O(n²))

Insertion Sort inserts each element into its proper place in the sorted part of the array.(Best Case: O(n) Average Case: O(n²)Worst Case: O(n²))

Merge Sort divides the array into smaller parts, sorts them, and merges them.(Best Case: O(n log n) Average Case: O(n log n)Worst Case: O(n log n))

Quick Sort selects a pivot element and partitions the array into smaller subarrays.(Best Case: O(n log n) Average Case: O(n log n)Worst Case: O(n²))

Conclusion :

From this practical, we learned that every sorting algorithm has its own advantages and disadvantages. Bubble Sort, Selection Sort, and Insertion Sort are simple but slower for large datasets. Merge Sort and Quick Sort are faster and more efficient for large datasets. We also understood that choosing the right sorting algorithm depends on the size of the data and the application requirements.

PRACTICAL 2 :

Summary :

In this practical, we implemented Linear Search and Binary Search algorithms and compared their execution time.

Linear Search checks each element one by one until the element is found.(Best Case: O(1)Average Case: O(n)Worst Case: O(n))

Binary Search searches by dividing the sorted array into two halves, so it is faster.(Best Case: O(1) Average Case: O(log n)Worst Case: O(log n))

Linear Search works on both sorted and unsorted arrays. Binary Search works only on sorted arrays.

Conclusion :

Linear Search is simple and works on both sorted and unsorted arrays. Binary Search is faster but works only on sorted arrays. The time analysis shows that Binary Search takes less time than Linear Search. Therefore, Binary Search is better for large sorted data, while Linear Search is suitable for small or unsorted data.

PRACTICAL-3

Summary

In this experiment, Heap Sort was implemented using Python. The algorithm first creates a Max Heap from the given elements and then repeatedly moves the largest element to the end of the list. The heap is adjusted after each step until the complete list is sorted. Execution time was also measured to observe the performance of the algorithm.

Conclusion

Heap Sort is an efficient sorting algorithm that provides O(n log n) time complexity in the best, average, and worst cases. It works in-place and is suitable for sorting large datasets. This experiment helped in understanding heap creation, heapify operations, element extraction, and sorting using a binary heap.

PRACTICAL-4

Summary

Factorial of a number was calculated using two methods: Iterative and Recursive. The iterative method uses a loop to multiply numbers from 1 to n, while the recursive method calls itself with n-1 until it reaches the base case of 0 or 1. Both methods produce the same factorial result.

Conclusion

The experiment helped understand the difference between iteration and recursion. The iterative method uses less memory, while the recursive method provides a simpler and more mathematical approach. Both methods have O(n) time complexity and can be used to calculate factorial effectively.

PRACTICAL-7

Summary

The Making Change Problem was implemented using Dynamic Programming. The program stores previously calculated results and uses them to find the minimum number of coins required for the given amount.

Conclusion

Dynamic Programming provides an efficient solution to the Making Change Problem by avoiding repeated calculations. It is useful when the problem contains overlapping subproblems and optimal substructure.

PRACTICAL-5

Summary

The Knapsack problem is a Dynamic Programming problem used to select items with maximum total value while keeping the total weight within the given capacity. Each item can either be selected or not selected. A DP table is used to store the best possible value for different capacities and items.

Conclusion

The Knapsack problem demonstrates how Dynamic Programming can efficiently solve optimization problems by breaking them into smaller subproblems. The method avoids repeated calculations and finds the maximum possible profit while satisfying the capacity constraint.

PRACTICAL-6

Summary

Matrix Chain Multiplication uses Dynamic Programming and a matrix to find the optimal order of multiplying matrices. It avoids unnecessary calculations by storing the minimum cost of smaller matrix chains.

Conclusion

The Matrix Chain Multiplication problem demonstrates how Dynamic Programming can optimize matrix multiplication. By checking different possible parenthesizations and storing their minimum costs, we can find the most efficient multiplication order with O(n³) time complexity.


PRACTICAL 7:

Summary :

The Making Change Problem was implemented using the Dynamic Programming technique. The main objective of the program is to find the minimum number of coins required to make a given amount. The program uses a dp array to store the minimum coins needed for each amount from 0 to the given amount. By using previously calculated values, repeated calculations are avoided and the solution becomes more efficient.

Time Complexity: O(n × amount)
Space Complexity: O(amount)

Conclusion :

The Dynamic Programming approach provides an efficient solution to the Making Change Problem. It follows the concept of optimal substructure and overlapping subproblems. By storing the solutions of smaller amounts, the program can quickly calculate the solution for the required amount. This method is more efficient than checking all possible combinations. Therefore, Dynamic Programming is a useful technique for solving optimization problems such as the minimum coin change problem.

PRACTICAL 8:

Summary :
In this practical, a graph was implemented using an adjacency list in C++. Two important graph traversal techniques, DFS (Depth First Search) and BFS (Breadth First Search), were implemented. DFS explores a vertex as deeply as possible before backtracking, while BFS explores vertices level by level using a queue.

Conclusion
The practical demonstrates how graphs can be represented and traversed efficiently using DFS and BFS. DFS is useful for exploring paths and connected components, while BFS is useful for level-order traversal and finding the shortest path in an unweighted graph. Both algorithms have a time complexity of O(V + E) when an adjacency-list representation is used.

PRACTICAL 9:

Summary :

Prim’s Algorithm is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a connected weighted graph. It starts from one vertex and repeatedly selects the minimum-weight edge that connects a vertex in the MST to a vertex outside the MST. This process continues until all vertices are included.

PRACTICAL 10:

Summary :
Kruskal’s algorithm is a greedy algorithm used to find the Minimum Spanning Tree (MST) of a weighted, undirected graph. It sorts the edges in ascending order of their weights and selects the smallest edges without forming a cycle until
V
−
1
V−1 edges are selected.

Conclusion
Thus, Kruskal’s algorithm was successfully implemented in C++. It finds the Minimum Spanning Tree with the minimum total edge weight. This practical helped us understand the greedy approach and how to avoid cycles while selecting edges in a graph.

PRACTICAL 11 :

Summary :
The Floyd-Warshall algorithm is an important graph algorithm used to find the shortest distances between every pair of vertices in a weighted graph. It is based on the concept of dynamic programming. The algorithm checks all possible intermediate vertices and updates the distance matrix whenever a shorter path is found. It can handle positive and negative edge weights, but it does not work correctly when the graph contains a negative-weight cycle. The algorithm is simple to implement and is useful in network routing, transportation systems, and pathfinding applications. Its time complexity is \(O(n^3)\), and its space complexity is \(O(n^2)\).

Conclusion
Thus, the Floyd-Warshall algorithm was successfully implemented using C++. The program calculates the shortest distances between all pairs of vertices by repeatedly comparing the existing distance with the distance through an intermediate vertex. The final distance matrix provides the minimum distance between each pair of vertices. This practical helped in understanding the dynamic programming approach and its application to graph problems.

PRACTICAL 12 :

Summary :
The Travelling Salesman Problem (TSP) is a well-known optimization problem in which a salesman must visit every city exactly once and return to the starting city with minimum total travelling cost. This program uses the backtracking technique to explore possible routes and find the minimum cost. The cost matrix represents the travelling cost between cities, and a visited array keeps track of the cities already visited.

Conclusion
Thus, the Travelling Salesman Problem was successfully implemented in C++. The program explores possible tours, calculates their total costs, and identifies the minimum travelling cost. This practical helps in understanding backtracking and optimization techniques. The approach is useful in route planning, transportation, and logistics. Its worst-case time complexity is approximately \(O(n!)\), making it suitable mainly for a small number of cities.


